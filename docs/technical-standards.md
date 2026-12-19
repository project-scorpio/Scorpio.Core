# 技术规范（Technical Standards）

本文档描述 Scorpio.Core 的技术栈、构建体系、依赖与版本管理、发布元数据等技术规范。

## 1. 技术栈概览

| 维度 | 选型 |
| --- | --- |
| 语言 | C#（`LangVersion = latest`） |
| 目标框架 | `netstandard2.0` + `net5.0`~`net10.0`（详见下） |
| 构建系统 | MSBuild + SDK-style 项目、Cake 6.2.0、GitHub Actions（`windows-latest` / .NET 10） |
| 依赖管理 | NuGet 中央包版本管理（Central Package Management, CPM） |
| 单元测试 | xunit 2.4.2 + Shouldly 4.1.0（Moq / NSubstitute 模拟） |
| 覆盖率 | coverlet.collector（XPlat Code Coverage，OpenCover）+ ReportGenerator |
| 动态代理 | Castle.Core / Autofac.DynamicProxy / AspectCore（仅作依赖版本声明，运行时由外部容器接入） |
| 异步上下文 | Nito.AsyncEx.Context（`AsyncHelper.RunSync` 依赖） |

## 2. 目标框架

### 2.1 源码项目（`src/`）

`common.props` 定义：

```xml
<StandardTargetFrameworks>netstandard2.0;net5.0;net6.0;net7.0;net8.0;net9.0;net10.0</StandardTargetFrameworks>
```

`src/Directory.Build.props` 中 `TargetFrameworks = $(StandardTargetFrameworks)`。

### 2.2 测试项目（`test/`）

```xml
<MultiTargetFrameworks>netcoreapp3.1;net5.0;net6.0;net7.0;net8.0;net9.0;net10.0</MultiTargetFrameworks>
```

`test/Directory.Build.props` 中 `TargetFrameworks = $(MultiTargetFrameworks)`。

> 提示：测试使用 `netcoreapp3.1` 而非 `netstandard2.0`（netstandard 不可直接运行测试）。

## 3. 构建体系（MSBuild 层级）

构建属性通过嵌套导入层层叠加，靠近源码的配置优先级更高：

```
versions.props                      # 版本号生成
common.props                         # 作者/许可/产品元数据 + 目标框架列表 + LangVersion
Directory.Build.props（根）          # 导入 versions.props + common.props，定义 SourceRoot
Directory.Build.targets（根）        # 清空 RootNamespace，避免 SDK 默认根命名空间干扰
src/Directory.Build.props            # SrcRoot、GenerateDocumentationFile、EnforceCodeStyleInBuild、IsPackable、SourceLink
test/Directory.Build.props           # TestRoot、IsPackable=false、ServerGarbageCollection、统一注入测试包引用
```

### 3.1 源码项目关键设置

| 属性 | 值 | 说明 |
| --- | --- | --- |
| `GenerateDocumentationFile` | `true` | 生成 XML 文档（配合中文注释） |
| `EnforceCodeStyleInBuild` | `True` | 构建期强制执行代码风格 |
| `IsPackable` | `true` | 参与打包发布 |
| `SourceLinkCreate` | `true` | 生成 SourceLink 调试信息 |
| `SourceLinkOriginUrl` | `https://github.com/project-scorpio/Scorpio` | 源码链接来源 |

### 3.2 测试项目关键设置

| 属性 | 值 | 说明 |
| --- | --- | --- |
| `IsPackable` | `false` | 不参与打包 |
| `GenerateDocumentationFile` | `false` | 不生成文档 |
| `ServerGarbageCollection` | `true` | 启用服务器 GC |
| 公共包引用 | Microsoft.NET.Test.Sdk / xunit / xunit.runner.visualstudio / coverlet.collector | 统一注入到所有测试项目 |
| 公共项目引用 | `Scorpio.TestBase.csproj` | 统一引用测试基础设施 |

### 3.3 构建自动化

- `build.ps1` / `build.sh` / `build.cmd` 是统一入口，先确保满足 `build.config` 的 `DOTNET_VERSION=10.0.100`，再执行 `dotnet tool restore`、Cake 引导与 `build.cake`。
- `.config/dotnet-tools.json` 固定 Cake 6.2.0、ReportGenerator 5.5.11、SonarScanner 12.2.0。
- `build.cake` 定义 `Clean`、`Build`、`Test`、`Sonar`、`Package`、`Publish`、`Default`；实现在 `build/*.cake`，测试覆盖率配置在 `coverlet.runsettings`。
- `.github/workflows/ci.yml` 是唯一持续集成入口：`windows-latest` 上安装 .NET SDK 10.0.100，Windows PowerShell 调用 `./build.ps1`，上传 `TestResults/**`、`.coverreports/**` 与 `artifacts/*.nupkg`、`*.snupkg`。旧 `appveyor.yml` 已移除，Cake 暂时保留 AppVeyor 环境变量兼容分支用于过渡。
- CI 的 `Release` 构建按项目调用 `dotnet build`（先 `src` 后 `test`），测试仅运行 `net10.0` 并收集 OpenCover；本地默认 `Debug` 且会合并 HTML 覆盖率报告。

## 4. 中央包版本管理（CPM）

`Directory.Packages.props` 设置 `ManagePackageVersionsCentrally = true`，所有包版本集中声明，项目文件中 `PackageReference` 不再写版本号。

### 4.1 版本声明按目标框架区分

`Microsoft.Extensions.*` 系列包版本随目标框架变化：

| 目标框架 | Microsoft.Extensions.* 版本 |
| --- | --- |
| `netstandard2.0` | 3.1.31（额外含 `Microsoft.Bcl.AsyncInterfaces`、`Microsoft.Bcl.HashCode`、`System.Runtime.Loader`） |
| `net5.0` | 5.0.x（额外含 `Microsoft.Bcl.HashCode`、`System.Runtime.Loader`） |
| `net6.0` | 6.0.x |
| `net7.0` | 7.0.0 |
| `net8.0` | 8.0.0 |
| `net9.0` | 9.0.0 |
| `net10.0` | 10.0.0 |

### 4.2 条件包版本

| 包 | netstandard2.0 | 其它框架 |
| --- | --- | --- |
| `EasyNetQ.DI.Microsoft` | 6.5.2 | 7.3.2 |
| `AutoMapper` | 10.1.1 | 12.0.0 |

### 4.3 主要第三方包（不随框架变化）

| 包 | 版本 |
| --- | --- |
| Nito.AsyncEx.Context | 5.1.2 |
| AspectCore.Extensions.DependencyInjection | 2.2.0 |
| Autofac | 6.5.0 |
| Autofac.Extras.DynamicProxy | 6.0.1 |
| Castle.Core | 5.0.0 |
| Castle.Core.AsyncInterceptor | 2.1.0 |
| Newtonsoft.Json | 13.0.1 |
| System.Linq.Dynamic.Core | 1.2.18 |
| Quartz.Extensions.DependencyInjection | 3.4.0 |
| Quartz.Plugins.TimeZoneConverter | 3.4.0 |

### 4.4 测试包（`test/Directory.Packages.props`）

| 包 | 版本 |
| --- | --- |
| Microsoft.NET.Test.Sdk | 17.4.0 |
| xunit | 2.4.2 |
| xunit.runner.visualstudio | 2.4.5 |
| coverlet.msbuild | 3.1.2 |
| coverlet.collector | 3.2.0 |
| Shouldly | 4.1.0 |
| Moq | 4.18.2 |
| NSubstitute | 4.4.0 |
| Divergic.Logging.Xunit | 4.0.0 |

> 添加新包时：只在 `Directory.Packages.props` 中声明版本，项目文件内仅写 `<PackageReference Include="..." />`。

## 5. 版本号管理（`versions.props`）

- 主/次/修订版本：`VersionMajor=0`、`VersionMinor=1`、`VersionPatch=5` → `VersionPrefix = 0.1.5`。
- 构建号 `VersionBuild`：**自 2022-09-21 起的天数**（MSBuild 内联 `DateTime` 运算自动计算）。
- `AssemblyVersion = $(VersionPrefix).$(VersionBuild)`，形如 `0.1.2.xxxx`。
- `VersionSuffix` 当前为空。tag / 普通 CI 构建保留已提交后缀（空即正式版）；`dev` 分支非 PR 的每日构建在 Cake 中追加 `-dev.<GITHUB_RUN_NUMBER>`；本地构建使用自 2017-01-01 起天数的构建号。`Build` / `Package` 通过 MSBuild 属性 `Version`、`PackageVersion` 与 `FileVersion` 传入计算后的版本（`FileVersion = VersionPrefix.<BuildNumber>`），`AssemblyVersion` 仍由 `versions.props` 计算。

> 发版时修改 `VersionMajor/Minor/Patch`；构建号无需手工维护。

## 6. 代码分析与风格强制

- `EnforceCodeStyleInBuild = True`：构建期强制执行 `.editorconfig` 风格规则，风格问题将导致构建失败。
- 已接入 Sonar 规则（`S` 编号）分析；局部抑制使用 `[SuppressMessage]` 或 `#pragma warning disable`。
- XML 文档 `cref` 无法解析警告 `CS1574` 就地抑制。
- `Scorpio.TestBase.csproj` 设置 `SonarQubeTestProject=false`（标记为测试项目）。

## 7. 发布与打包元数据（`common.props`）

| 属性 | 值 |
| --- | --- |
| Authors | Zidan.Wang |
| Company | Pluto Studio |
| Product | Scorpio |
| Copyright | Copyright © Pluto Studio 2015-2022 |
| PackageLicenseExpression | MIT |
| PackageProjectUrl | https://project-scorpio.github.io/Scorpio.Core/ |
| RepositoryUrl | https://github.com/project-scorpio/Scorpio.Core |
| RepositoryType | git |

## 8. NuGet 源配置（`nuget.config`）

仅使用官方源（`<clear/>` 后仅保留 `https://api.nuget.org/v3/index.json`），不继承全局源。

## 9. 解决方案结构

- `Scorpio.Core.sln` / `Scorpio.Core.slnx`：传统与新版 XML 格式解决方案文件。
- `Scorpio.Core.lutconfig`：LUT（Lightweight Unit Test）配置——启用并行构建、并行测试，单用例超时 180 秒。

## 10. 键控服务兼容层

`.NET 8` 在 `Microsoft.Extensions.DependencyInjection` 中引入键控服务，但 `netstandard2.0`~`net7.0`
目标使用旧版 DI 包，不提供该能力。Scorpio.Core 不升级官方 DI 包版本，而是在
`!NET8_0_OR_GREATER` 条件下提供自研键控服务兼容层：

- 对外 API、命名空间与 .NET 8 原生一致：`AddKeyedSingleton/Scoped/Transient` 位于
  `Microsoft.Extensions.DependencyInjection`，`TryAddKeyed*`、`RemoveAllKeyed` 位于
  `Microsoft.Extensions.DependencyInjection.Extensions`，`GetKeyedService`、`GetRequiredKeyedService`、
  `GetKeyedServices` 与 `KeyedService`、`FromKeyedServicesAttribute`、`ServiceKeyAttribute`、
  `IKeyedServiceProvider`、`IServiceProviderIsKeyedService` 等辅助类型同命名空间提供。
- 键控注册使用独立的 `KeyedServiceRegistry` 保存，通过 `KeyedServiceDescriptor : ServiceDescriptor`
  表达，不与普通服务解析空间混合；`Bootstrapper.Create<T>()` 和 `AddScorpio<TStartupModule>()`
  默认使用 `KeyedServiceProviderFactory` 包装底层 Microsoft 容器。
- 支持键控 Singleton / Scoped / Transient 生命周期、作用域校验、`KeyedService.AnyKey` 兜底、
  开放泛型、对象相等性键语义与 `null` 键。
- 构造注入由 `KeyedServiceActivator` 实现：`[FromKeyedServices(key)]` 按键解析参数，
  `[ServiceKey]` 注入当前解析使用的键；普通服务若构造函数使用键控特性，会在容器构建前
  被替换为键控感知工厂。
- `net8.0`/`net9.0`/`net10.0` 不编译兼容类型，继续使用原生键控服务，避免同名类型冲突。
- 直接调用 `services.BuildServiceProvider()` 不会启用键控解析，应使用 Scorpio 框架路径或
  兼容层提供的 `BuildKeyedServiceProvider()` 显式入口。

详细需求与实现见 [键控服务兼容方案需求文档](requirements/keyed-services-compatibility.md) 和
[键控服务兼容层技术实现方案](technical-design/keyed-services-compatibility.md)。
