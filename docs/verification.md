# CI 迁移验证记录

本记录对应把 Scorpio.Core 的原 AppVeyor 流程迁移到 GitHub Actions 的 `ci/github-actions` 分支。环境为 Windows、本机 .NET SDK 10.0.103 / 11.0.100、GitHub Actions `windows-latest`。

## 1. 本地入口

命令（仓库根目录）：

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\build.ps1 --openCoverage=false
```

- 结果：PASS，退出码 0；`Clean → Build → Test` 执行，`Sonar / Package / Publish` 在本地被跳过。
- 测试：Scorpio.Utilities.Tests 379 通过、Scorpio.Tests 263 通过、Scorpio.Hosting.Tests 3 通过，共 645 通过；Scorpio.TestBase 无测试（正常）。存在测试代码的旧警告（SYSLIB0051 / CS0105），0 error。
- 覆盖率：`TestResults/**/coverage.opencover.xml` 已生成，ReportGenerator 输出 `.coverreports/index.html`。

## 2. GitHub Actions 环境模拟（本地进程）

模拟 GHA 时清空 `SONAR_TOKEN`、`NUGET_API_KEY`（或只在 push dev/tag 时设置临时本地目录源与占位 key），验证真实脚本的分支行为。

| 场景 | 设置要点 | 预期 / 实际 |
| --- | --- | --- |
| `push main`，无 token | `GITHUB_ACTIONS=true`, `GITHUB_EVENT_NAME=push`, `GITHUB_REF=refs/heads/main`, `GITHUB_RUN_NUMBER=7001` | EXIT 0；Sonar 警告 `Skipping Sonar analysis because SONAR_TOKEN is not set.` 后 fallback Build/Test；无 Package/Publish，`artifacts` 为空 |
| PR → `dev`，无 token | `GITHUB_EVENT_NAME=pull_request`, `GITHUB_REF=refs/pull/77/merge`, `GITHUB_HEAD_REF=feature/demo`, `GITHUB_BASE_REF=dev`, `GITHUB_RUN_NUMBER=9001` | EXIT 0；警告跳过 Sonar 后 fallback Build/Test；源分支虽基于 `dev`，因为 `IsPullRequest=true`，不进入 Package/Publish，`artifacts` 为空 |
| `push dev`，无 token，本地目录源 | `GITHUB_REF=refs/heads/dev`, `GITHUB_RUN_NUMBER=7042`, `NUGET_SOURCE=NUGET_SYMBOL_SOURCE=<临时 core-dev 目录>`, `NUGET_API_KEY=local-test-key` | EXIT 0；Clean→Sonar fallback→Package→Publish；版本 `0.1.5-dev.7042`；三个普通包（Scorpio、Scorpio.Hosting、Scorpio.Utilities）与三个 `.snupkg` 生成；本地文件夹源只落普通包 |
| `push tag v0.1.5`，无 token，本地目录源 | `GITHUB_REF=refs/tags/v0.1.5`, `GITHUB_RUN_NUMBER=8055`, 临时 `core-tag` 源, key 占位 | EXIT 0；Clean→Sonar fallback→Package→Publish；版本 `0.1.5`；三个普通 `.nupkg`；`Publish` 还推三个 `.snupkg`。读取 zip 内 nuspec 得 id 为 `Scorpio`/`Scorpio.Hosting`/`Scorpio.Utilities`，version `0.1.5`，authors `Zidan.Wang` |

未单独模拟：缺失 `NUGET_API_KEY` 时发布抛错；真实远程 NuGet 推送。

## 3. GitHub Actions 真实运行

- PR：[#12](https://github.com/project-scorpio/Scorpio.Core/pull/12)，来源分支 `ci/github-actions`。
- 迁移后的首次真实运行（PR 事件，run `50498353484`）：构建和测试成功（645 tests），但 SonarScanner `end` 失败：`You are running CI analysis while Automatic Analysis is enabled.` 原因是 Core 的 SonarCloud 项目在迁移前已开启 Automatic Analysis，与 CI 扫描互斥。已关闭该项目的 Automatic Analysis（一次性设置），工作流本身不需要该设置步骤。
- 复跑真实运行（PR 事件，run [50499185404](https://github.com/project-scorpio/Scorpio.Core/actions/runs/50499185404)，run_number `2`）：**成功**，耗时约 5 分 19 秒。`Set up job → Checkout repository → Set up .NET SDK → Build, test, analyze and publish → Upload test and coverage reports → Upload packages → Post ... → Complete job` 全部成功；CI 调用 SonarScanner 完成分析（无缺失 token 的跳过警告）。
- PR 运行产物：仅 `test-results-2-1`（约 1.29 MB，包含 `TestResults` 与 `.coverreports`）；无 `packages-*`（PR 不打包，符合预期）。
- SonarCloud 的 PR Quality Gate API 返回 `ERROR`：新代码覆盖率 `0.0%`（要求 ≥ 80%），其余 new reliability/security/maintainability/duplication/security hotspots 条件通过。该门禁是 SonarCloud 的独立结论，不是 GitHub Actions 步骤失败；新代码覆盖率结果可能受仅改动构建/文档脚本及覆盖率映射影响，后续可按项目质量规则单独治理。
- 上述成功运行的 workflow 提交含一次临时的 SonarCloud 设置步骤；设置生效后已在后续提交移除。最终仓库工作流只保留正常的 Build/Test/Analyze/Upload 步骤。
- 清理后最终复跑（PR 事件，run [50499846716](https://github.com/project-scorpio/Scorpio.Core/actions/runs/50499846716)，run_number `3`，提交 `901066b`）：**成功**，2026-12-19T14:42:14Z 完成（约 5 分 05 秒）；步骤 1–13 全部 success（Set up job、Checkout、Set up .NET SDK、Build/Test/Analyze/Publish、Upload test and coverage reports、Upload packages、Post steps、Complete job）。产物仅 `test-results-3-1`（1,286,540 bytes），无 packages 正常。PR 检查中 GitHub Actions `Windows / .NET 10` 为 SUCCESS；SonarCloud Code Analysis 为 FAILURE（即上述 PR Quality Gate）；AppVeyor 的 branch/pr 两项为 PENDING（旧集成，非本工作流产生）。

## 4. 边界与后续

- 本机验证使用临时本地目录源与占位 key，不代表真实 NuGet/MyGet 凭据可用；远端发布仍需在 GitHub Secrets 配置并实际运行观察。
- SonarCloud 的 Quality Gate 是独立服务器端结论；本次只记录工作流是否成功运行分析。
- PR 合并由仓库维护者按分支保护与评审规则决定；本记录不代替合并操作。
