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

待 `ci/github-actions` 分支推送并创建 PR 后补记 run 编号、各 job 步骤结果与 artifact。

## 4. 边界与后续

- 本机验证使用临时本地目录源与占位 key，不代表真实 NuGet/MyGet 凭据可用；远端发布仍需在 GitHub Secrets 配置并实际运行观察。
- SonarCloud 的 Quality Gate 是独立服务器端结论；本次只记录工作流是否成功运行分析。
- PR 合并由仓库维护者按分支保护与评审规则决定；本记录不代替合并操作。
