# AgentHub

在 Mac 和 Windows 上查看编码 Agent 的使用额度、活动状态和更新时间。

**[下载安装包](https://github.com/JeremyCruzFang/AgentHub/releases/tag/v1.0.0-preview.1)** · [English guide](usage_guide.md) · [隐私政策](https://agenthub-support.pages.dev/privacy)

本仓库公开安装包、使用说明和第三方许可说明。AgentHub 应用源码不在此仓库中。

## 下载哪个文件

| 平台 | 文件 | 适用范围 |
| --- | --- | --- |
| macOS | `agenthub_macos_1.0.0_build4_universal.zip` | macOS 14 或更新版本，Apple 芯片与 Intel；包含采集器、菜单栏界面和 Widget |
| Windows | `AgentHub-Windows-2026-11-18-182618-Setup.exe` | Windows 11 x64；当前用户安装程序 |
| Windows | `AgentHub-Windows-2026-11-18-182618.zip` | 同一 Windows 桌面版的解压运行包；保留所有 DLL |

GitHub 自动生成的 **Source code** 附件只包含此公开仓库的文档，不是应用安装包。校验值见 [SHA256SUMS.txt](SHA256SUMS.txt)。第三方许可文件见 [notices](notices/) 和 Release 中的 `third_party_notices.zip`。

## Mac 安装与连接

1. 下载并解压 macOS ZIP，将 `AgentHub.app` 放入 Applications。若已有旧版本，先退出旧版并保留其备份。
2. 打开 AgentHub，从菜单栏进入 Settings，选择这台 Mac 上已安装的 Agent。
3. 部分额度可以从本地日志读取；精确的 Running/Idle 状态需要在 App 内审阅并启用对应 Hook。
4. 如需连接 iPhone/iPad，在 Mac 登录 iCloud，打开 Settings → General → Connect iPhone，使用移动端扫描二维码或打开分享链接。保持采集器运行并联网。

Mac 下载包是 **采集器**；App Store/TestFlight 中的 **AgentHub Mac** 是单独的沙盒查看器，需要同一台 Mac 上的采集器提供数据。移动端也需要单独安装；本次 GitHub Release 不提供 iOS、Watch 或 Mac App Store 安装包。

Mac 包使用 Developer ID 签名，已通过 Apple 公证并附带公证票据。不需要关闭 Gatekeeper 或 SIP。

## Windows 安装与使用

1. 运行 Setup.exe，选择安装目录；或者完整解压 ZIP 后打开 `AgentHub.exe`。
2. 关闭主窗口后应用留在托盘运行；从开始菜单或托盘图标重新打开。使用 Settings → Quit AgentHub 完全退出。
3. 在 Settings 选择 Agent。Hook、开机启动、实时额度请求及 iCloud 同步分别启用，安装本身不会自动开启这些功能。
4. 如需同步，使用应用内 iCloud Sign In，在 Apple 页面完成登录。此包使用 Production 环境，适配 TestFlight/App Store 数据库。

Windows 安装包尚无 Authenticode 发布者签名，系统可能提示未知发布者。请核对下载来源与 SHA-256；不要关闭系统安全防护。无需安装 Swift 编译器。测试覆盖 Windows 11 x64；原生 Windows ARM64 支持未在此版本承诺。

## 当前验证范围

这是首个公开预览下载版本，保留预览版本标记。2026 年 11 月 26 日，开发者确认已亲自验证配对和正常使用流程。

- Mac：签名完整性、Apple 公证、公证票据、Gatekeeper、Production iCloud 权限及双架构已检查。
- Windows：本地采集、桌面刷新、重新打开窗口、升级安装及采集器退出已在开发用 Windows 电脑验证；下载包与该版本的校验值一致。
- 配对和正常使用已由开发者个人验收；本次发布检查没有重复进行完整端到端测试。
- 干净 Windows 环境、Intel Mac 运行及 Watch 后台刷新时序未在本次发布检查中独立验证。窗口及 Widget 的更新时间受系统调度和上游数据影响。

iOS 与原生 macOS 查看器的 1.0.0（build 4）已于 2026 年 11 月 26 日提交 App Store，当前为“等待审核”。审核通过后采用手动发布；公开下载安装包不代表 App Store 已批准。

## 卸载与支持

Mac：先在 Settings 断开已连接的 Hooks、停止分享并退出 App，再将 `AgentHub.app` 移入废纸篓。不要直接清空其他 Agent 的配置目录。

Windows：先在应用中断开已连接的 Hooks、关闭开机启动并退出，然后从 Windows Settings 卸载。用户配置和凭据会保留，升级时保留的旧安装目录也不会自动删除。

问题可通过 [Issues](https://github.com/JeremyCruzFang/AgentHub/issues) 提交。请附版本号、系统版本、操作步骤与经过遮盖的截图；不要公开 API Key、密码、分享链接/二维码或编码会话日志。
