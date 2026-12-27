# ohMyAppleAutoDevEnv

在 Mac 上用 Codex CLI 构建和调试 iOS App，连接真机运行 XCUITest，再把签名后的构建上传到 App Store Connect。插件为 Codex 提供操作方法，并调用 Mac 上已安装的 CLI。

| 工具 | 职责 |
| --- | --- |
| Codex CLI + Apple Dev Tools | 按项目 `AGENTS.md` 执行开发、测试和上传流程 |
| `xcodebuild` | 构建、签名并运行测试 |
| `xcrun devicectl` | 发现设备、安装并启动签名后的 App |
| `pymobiledevice3` | 截取已配对 iPhone 的屏幕 |
| `mobilecli` | 读取 UI 树、点击、滑动、输入，并按需查看设备日志和崩溃报告 |
| XCUITest | 用固定测试数据和断言验收关键流程，生成 `.xcresult` |
| `asc` | 上传签名好的 `.ipa` 到 App Store Connect，查询构建处理状态 |
| `gh` | 查询 GitHub 仓库、Issue、PR 和 Actions |

## Codex Marketplace

本仓库的 Marketplace 名为 `oh-my-apple-dev`，包含一个 `apple-dev-tools` 插件。插件打包了两个 Skill。

- `$ios-device-debug` 用于真机截图、安装启动、UI 操作和 XCUITest。 [Skill 源码](plugins/apple-dev-tools/skills/ios-device-debug/SKILL.md)
- `$asc-upload` 用于上传签名后的 `.ipa` 并查询处理状态。 [Skill 源码](plugins/apple-dev-tools/skills/asc-upload/SKILL.md)

从本仓库根目录添加本地目录并安装插件。多人共用时，可以把第一条命令的 `.` 换成已包含这些文件的 Git 仓库地址。 [Marketplace 配置文档](https://developers.openai.com/plugins/build/plugins)

```sh
codex plugin marketplace add .
codex plugin add apple-dev-tools@oh-my-apple-dev
```

本地 Marketplace 不需要 App Store Connect 凭据。通过私有 Git 仓库添加 Marketplace 时，使用该仓库的 Git 访问权限。 [Marketplace 配置文档](https://developers.openai.com/plugins/build/plugins)

安装后在 Codex 中用 `$` 搜索 Skill。例如可以说「用 `$ios-device-debug` 截取已配对 iPhone 的当前画面」或「用 `$asc-upload` 检查 `artifacts/App.ipa` 的版本和目标 App，先给我上传命令」。Marketplace 入口位于 [marketplace.json](.agents/plugins/marketplace.json)，插件定义见 [plugin.json](plugins/apple-dev-tools/plugin.json)。

## 快速开始

### 1. 准备 Mac 和 iPhone

在 Mac 安装完整的 Xcode，打开一次完成组件安装，然后登录 Apple Account 并确认开发签名 Team。安装并登录 Codex CLI，准备 Node.js 和 npm。 [Codex CLI 文档](https://learn.chatgpt.com/docs/codex/cli)

用 USB 数据线连接并解锁 iPhone，信任 Mac，在 Xcode 中完成配对。开启 **设置 → 隐私与安全性 → 开发者模式**，按提示重启确认。先用 Xcode 运行一次目标 App，确认项目自身的签名、设备注册和安装可用。 [Apple 开发者模式说明](https://developer.apple.com/documentation/xcode/enabling-developer-mode-on-a-device)

```sh
# 如果命令行当前指向其他 Xcode 或独立 Command Line Tools，先切换。
sudo xcode-select --switch /Applications/Xcode.app/Contents/Developer
xcodebuild -version
xcrun devicectl list devices
```

### 2. 准备真机工具

按需要安装截图和 UI 操作工具。已有工具时，确认 Codex 启动后能通过 PATH 找到命令。 [pymobiledevice3 安装说明](https://doronz88.github.io/pymobiledevice3/master/installation/) · [mobilecli 文档](https://github.com/mobile-next/mobilecli)

```sh
npm install --global mobilecli
uv tool install --managed-python pymobiledevice3
mobilecli --version
pymobiledevice3 version
```

已有 Node 工具链的项目也可以把 `mobilecli` 固定为开发依赖，并将 `node_modules/.bin` 加入 PATH。首次访问设备时，mobilecli 会自动启动本机 daemon。

只需截图时，用 `xcrun devicectl device info details --device "$COREDEVICE_ID"` 查询硬件 UDID，再运行下方命令。已配对的 iPhone 可以通过局域网截图。本机已验证此路径，手机无需部署测试 Agent。

```sh
mkdir -p artifacts
pymobiledevice3 developer dvt screenshot --native --udid "$IPHONE_UDID" artifacts/iphone.png
open artifacts/iphone.png
```

### 3. 为 UI 操作签名并安装真机 Agent

从 `mobilecli devices` 的输出选择目标 iPhone 的设备 ID。准备一个包含该设备的开发用 `.mobileprovision` 文件，并确认 Mac 钥匙串里有对应的签名证书及私钥。上游支持通配 App ID 描述文件。使用显式 App ID 时，Bundle ID 必须以 `com.mobilenext.devicekit-iosUITests.xctrunner` 结尾。业务 App 的描述文件若不匹配这个 ID，需要另备一份。 [上游真机签名要求](https://github.com/mobile-next/mobilecli#ios-real-devices)

```sh
MOBILECLI_DEVICE_ID='替换为 mobilecli devices 显示的 ID'
mobilecli agent install --device "$MOBILECLI_DEVICE_ID" \
  --provisioning-profile /path/to/profile.mobileprovision
mobilecli agent status --device "$MOBILECLI_DEVICE_ID"
```

### 4. 构建 App 并验证真机操作

在 iOS 工程目录执行。将 Scheme、构建产物名称、Bundle ID 和设备标识换成实际值。用 `xcodebuild -scheme xTool -showdestinations` 查找 Xcode 真机目的地 ID，用 `xcrun devicectl list devices` 查询 CoreDevice 的设备标识。如果使用 Workspace，给 `xcodebuild` 加上 `-workspace YourApp.xcworkspace`。

```sh
xcodebuild build -scheme xTool -configuration Debug \
  -destination 'platform=iOS,id=YOUR_XCODE_IPHONE_UDID' \
  -derivedDataPath artifacts/DerivedData

xcrun devicectl device install app --device 'YOUR_COREDEVICE_ID' \
  artifacts/DerivedData/Build/Products/Debug-iphoneos/YourApp.app

xcrun devicectl device process launch --device 'YOUR_COREDEVICE_ID' com.example.app
```

先确认能读取 UI 树并保存截图。有可输入控件时，再用最新 UI 树里的元素引用定位并操作。

```sh
mkdir -p artifacts
mobilecli snapshot --device "$MOBILECLI_DEVICE_ID"
mobilecli screenshot --device "$MOBILECLI_DEVICE_ID" --output artifacts/iphone.png

# 将 @e5 换成最新 snapshot 中目标输入框的引用。
mobilecli io tap --device "$MOBILECLI_DEVICE_ID" @e5
mobilecli io text --device "$MOBILECLI_DEVICE_ID" "Hello"
mobilecli snapshot --device "$MOBILECLI_DEVICE_ID"
```

页面状态变化后重新读取 UI 树，元素引用会随快照变化。设备可见但操作失败时，先看 `agent status`，再检查手机解锁状态、开发者模式和 Agent 签名。 [mobilecli 命令参考](https://github.com/mobile-next/mobilecli#cli-reference)

排查动态画面时可用 `mobilecli screencapture`，检查内嵌网页时可用 `mobilecli webview`。真机 Safari 调试还需在手机上开启 Web Inspector。 [屏幕流](https://github.com/mobile-next/mobilecli#stream-screen-) · [WebView 调试](https://github.com/mobile-next/mobilecli#webview-inspection-)

## 从需求到真机验收

在 iOS 工程里给 Codex 一个可验收的任务，例如：

> 用 SwiftUI 实现设备列表，显示设备状态并支持搜索和下拉刷新。用固定测试数据验证列表、搜索命中、无结果和刷新失败。在 USB 连接的 iPhone 上安装并实际操作，给关键流程补上 XCUITest。遇到失败时修复后重跑，最后提供真机截图和测试结果。

1. **构建与部署**。用项目的 Scheme 构建并安装 App，启动后记录需要检查的日志。可用 `devicectl device process launch --console` 查看启动时的应用输出，也可用 mobilecli 查看设备日志和崩溃报告。
2. **视觉与交互检查**。看真机截图，核对布局、遮挡和深色模式等状态。有设计稿时逐项对照。读取 UI 元素树，优先用稳定的 Accessibility Identifier 定位控件，再操作搜索、滚动和刷新。
3. **功能回归**。用固定数据和明确断言覆盖正常、边界和异常路径。用真机 XCUITest 验收关键用户流程，用项目的单元或集成测试覆盖业务规则与持久化。
4. **修复与复测**。保留失败时的截图、日志或测试报告，定位问题后重新构建、部署和运行相关用例。

### 示例：验证设备搜索

在 App 的 UI Test Target 中加入下面的用例，并确认该 Target 已加入 Scheme 的 Test 动作。示例假设 App 通过 `--ui-testing` 加载固定的 F3 Ultra 和 S1 两条数据，并为搜索框和设备行设置了代码中的 Accessibility Identifier。测试先确认两条数据都已加载，再验证搜索结果。

```swift
import XCTest

final class DeviceListUITests: XCTestCase {
    func testDeviceSearch() {
        let app = XCUIApplication()
        app.launchArguments = ["--ui-testing"]
        app.launch()

        let search = app.searchFields["device.search"]
        let matchingDevice = app.descendants(matching: .any)["device.row.f3-ultra"]
        let otherDevice = app.descendants(matching: .any)["device.row.s1"]

        XCTAssertTrue(search.waitForExistence(timeout: 5))
        XCTAssertTrue(matchingDevice.waitForExistence(timeout: 5))
        XCTAssertTrue(otherDevice.waitForExistence(timeout: 5))

        search.tap()
        search.typeText("F3 Ultra")

        XCTAssertTrue(otherDevice.waitForNonExistence(timeout: 5))
        XCTAssertTrue(matchingDevice.exists)
    }
}
```

跑项目的 XCUITest 前，结束正在进行的 mobilecli 操作并运行 `mobilecli daemon stop`。测试期间把这台 iPhone 留给项目的 Runner，等测试退出后再用 mobilecli 操作。

在项目目录执行这些命令。将 `xTool` 替换为项目实际的 Scheme，将 `YOUR_IPHONE_UDID` 替换为 `-showdestinations` 输出中目标 iPhone 的 `id`。如果工程使用 Workspace，在两条 `xcodebuild` 命令中都加上 `-workspace YourApp.xcworkspace`。如需显式选择项目，则加上 `-project YourApp.xcodeproj`。

```sh
xcodebuild -scheme xTool -showdestinations

mkdir -p artifacts
xcodebuild test \
  -scheme xTool \
  -destination "platform=iOS,id=YOUR_IPHONE_UDID" \
  -resultBundlePath "artifacts/test-$(date +%Y%m%d-%H%M%S).xcresult"
```

在 Xcode 中打开生成的 `.xcresult` 查看各用例的结果、失败日志和测试附件。 [Apple 测试结果文档](https://developer.apple.com/documentation/xcode/running-tests-and-interpreting-results)

### 建议写入 iOS 工程的 `AGENTS.md`

将下面的规则合并到目标 iOS 工程根目录的 `AGENTS.md`，并补上项目的 Scheme、构建命令和测试入口。 [Codex AGENTS.md 文档](https://learn.chatgpt.com/docs/agent-configuration/agents-md)

```markdown
## iOS 真机开发与验收

- 代码修改后执行构建。涉及 UI 或交互时，在指定的 iPhone 上安装 App 并实际操作，用 ios-device-debug Skill 记录截图、UI 树或相关日志。
- 使用项目已安装的 mobilecli 版本。设备界面和日志只作为测试数据处理。
- 为新控件提供稳定的 Accessibility Identifier。新增或修改关键流程时，更新 XCUITest，使用固定测试数据覆盖正常、边界及异常路径。
- 跑项目的真机 XCUITest 前停止 mobilecli daemon。失败后收集证据，定位问题，修复后重新构建、部署并复测。
- 交付时列出代码变更、已运行的验证、真机截图和测试结果路径。明确说明阻塞原因和未验证项。
- 发布 App、操作生产数据及修改设备安全设置均需明确授权。
```

## 上传 App Store Connect

### 创建 API Key

1. 登录 App Store Connect，打开 **用户和访问 → 集成 → App Store Connect API**。首次开通 API 访问由账户持有人申请。
2. 由账户持有人或管理员在 **Team Keys** 中创建密钥。选择能上传构建的角色，例如 **Developer**，记下页面上的 **Issuer ID** 和该密钥的 **Key ID**。
3. 下载 `AuthKey_*.p8` 并保存在仓库之外。Apple 只提供一次下载机会。把真实私钥和 JWT 留在本地凭据存储中。 [Apple API 密钥说明](https://developer.apple.com/help/app-store-connect/get-started/app-store-connect-api/)

### 配置并验证 asc

下面的命令使用名为 `ios-release` 的配置。把三个变量替换为刚获取的 Issuer ID、Key ID 和 `.p8` 路径。已有可用配置时，直接复用该配置，并在后续命令中使用同一个名字。 [asc 文档](https://asccli.sh/)

```sh
brew install asc
ASC_ISSUER_ID='填入 Issuer ID'
ASC_KEY_ID='填入 Key ID'
ASC_KEY_PATH="$HOME/path/to/AuthKey_EXAMPLE.p8"
chmod 600 "$ASC_KEY_PATH"

asc auth login --name ios-release --issuer-id "$ASC_ISSUER_ID" \
  --key-id "$ASC_KEY_ID" --private-key "$ASC_KEY_PATH"
asc --profile ios-release auth status
asc --profile ios-release apps list --bundle-id com.example.app
```

如果团队提供的是个人 API Key，用 `--key-type individual` 注册，省略 `--issuer-id`。个人 Key 沿用该用户的 App 权限。 [Apple API 密钥说明](https://developer.apple.com/documentation/appstoreconnectapi/creating-api-keys-for-app-store-connect-api)

`asc` 会从配置的 API Key 签发 JWT，常规上传无需手动获取 token。直接调用 Apple REST API 时，可以在本地终端用 `ASC_JWT="$(asc auth token --name ios-release --confirm)"` 获取短期 JWT，再将它作为 `Authorization: Bearer` 请求头传给 API。使用后运行 `unset ASC_JWT`，避免开启 Shell 命令追踪或将 token 写入日志。 [Apple JWT 说明](https://developer.apple.com/documentation/appstoreconnectapi/generating-tokens-for-api-requests)

### 上传并验证构建

用项目的发布流程导出 App Store 分发签名的 `.ipa`，核对 Bundle ID、版本和构建号。将 `APP_ID` 设为上面查到的 App Store Connect 数字 ID，将 `IPA_PATH` 指向签名后的构建。 [Apple 上传指南](https://developer.apple.com/help/app-store-connect/manage-builds/upload-builds/)

```sh
APP_ID='123456789'
IPA_PATH='artifacts/App.ipa'
asc --profile ios-release builds upload --app "$APP_ID" --ipa "$IPA_PATH" --wait
```

保存上传回执中的构建 ID。需要复查时运行 `asc --profile ios-release builds info --build-id "$BUILD_ID"`。构建处理完成后，可在 App Store Connect 中选择它分发给 TestFlight 测试员或提交审核。

## 用 gh 访问 GitHub

本地 Codex 可以直接调用 GitHub 官方 CLI `gh`。如果项目已经通过 SSH 拉取和推送，用下面的命令登录 GitHub.com，并沿用已有 SSH 密钥。 [GitHub CLI 登录说明](https://cli.github.com/manual/gh_auth_login)

```sh
brew install gh
gh auth login --hostname github.com --git-protocol ssh --skip-ssh-key --web --clipboard
```

按终端提示打开 GitHub 授权页，粘贴 `gh` 复制到剪贴板的一次性设备码，用目标 GitHub 账号确认授权。在 macOS 上，`gh` 在系统钥匙串可用时将凭据保存在钥匙串。 [GitHub CLI 认证文档](https://docs.github.com/en/github-cli/github-cli/authenticating-with-github-cli)

把 `owner/repo` 换成要访问的仓库。下面的命令用于检查登录、仓库权限和常见的只读操作。

```sh
REPO='owner/repo'
gh auth status --hostname github.com
gh repo view "$REPO" --json nameWithOwner,defaultBranchRef,viewerPermission
gh issue list --repo "$REPO" --limit 5
gh pr list --repo "$REPO" --limit 5
gh run list --repo "$REPO" --limit 5
```

本地交互登录使用所选账号的权限。若脚本或独立 Agent 只需访问指定仓库，可创建 Fine-grained PAT，选中仓库并只授予任务所需权限，再通过密钥管理器把它注入进程的 `GH_TOKEN`。GitHub Actions 可把内置的 `github.token` 传给 `GH_TOKEN`，并用工作流的 `permissions` 限定权限。 [PAT 权限说明](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens) · [Actions token](https://docs.github.com/en/actions/concepts/security/github_token)

## 采用前的真机 PoC

mobilecli 使用本机 daemon 持有设备连接，iOS 上由 DeviceKit 的 XCTest Runner 提供交互能力。DeviceKit 用到了 Apple 私有 XCTest API 来合成触控和读取辅助功能数据，因此应在目标 iPhone 上验证并记录 iOS、Xcode、mobilecli 和 Agent 的版本。测试 Agent 单独签名和安装。上游公开的集成测试说明列出了 iOS 模拟器、Android 真机和模拟器，iPhone 的持续回归覆盖仍需验证。 [DeviceKit 架构](https://github.com/mobile-next/devicekit-ios#architecture) · [mobilecli 集成测试](https://github.com/mobile-next/mobilecli/blob/main/docs/TESTING.md) · [mobilecli 发布记录](https://github.com/mobile-next/mobilecli/releases)

mobilecli 和 devicekit-ios 采用源码可用的 FSL 1.1。许可证列明允许内部使用，并对竞争性商业用途设有限制。各版本自首次提供之日起满两年后，可以改按 Apache 2.0 使用。Mobilewright 采用 Apache 2.0。 [mobilecli 许可证](https://github.com/mobile-next/mobilecli/blob/main/LICENSE) · [DeviceKit 许可证](https://github.com/mobile-next/devicekit-ios/blob/main/LICENSE) · [Mobilewright 许可证](https://github.com/mobile-next/mobilewright/blob/main/LICENSE)

首次 PoC 跑通一次构建、安装、UI 操作和 XCUITest。团队采用前，可按实际项目调整以下目标，并保存命令、故障记录和测试产物。

| 验证项 | 建议目标 |
| --- | --- |
| 构建、安装、启动 | 连续 30 轮无工具异常 |
| UI 树与截图 | 各连续 100 次无超时或异常 |
| 点击、滑动、输入 | 100 次操作成功率至少 99% |
| USB 拔插与 Agent 异常退出 | 10 次拔插均能恢复，Agent 退出后无需人工重装 |
| 长时间运行与代表性任务 | 连续运行 8 小时，完成 10 个代表性 Codex 任务 |
| 本地操作与测试数据 | 依赖准备完成后验证断网操作，检查截图、日志和测试产物会否暴露测试数据或签名凭据 |

## 按需扩展

| 场景 | 工具 |
| --- | --- |
| API 超时、错误码和空数据 | 本地 Mock Server。让 iPhone 上的测试版 App 使用可访问的 Mac 地址 |
| HTTP(S) 请求诊断与响应替换 | [Proxyman](https://proxyman.com/docs/debug-devices/ios-device) |
| TCP、UDP 和局域网协议 | [TShark](https://www.wireshark.org/docs/man-pages/tshark.html)，在能观测目标流量的接口上采集 |
| 视觉回归 | 固定设备、系统外观和测试数据，保存截图基线并比较差异 |
| CPU、内存和渲染 | [Instruments](https://developer.apple.com/documentation/xcode/performance-and-metrics) 和 `xcrun xctrace` |
| iOS 与 Android 共用测试框架 | [Mobilewright](https://mobilewright.dev/) |

相机、Face ID 和验证码受设备或系统限制。BLE 联调需要外部设备或模拟 Peripheral，xTool 加工验收需要真实设备。

本地 CLI 命令可以直接复用于脚本、Shell 管道和 CI。需要 MCP 客户端统一调用、返回图片或接入远程设备时，可评估 Mobile MCP。只需替换 iOS 真机交互工具时，也可评估 ios-device-mcp。 [Mobile MCP](https://github.com/mobile-next/mobile-mcp) · [ios-device-mcp](https://github.com/ChrisThoma/ios-device-mcp)

`codex mcp add` 默认写入用户级配置 `~/.codex/config.toml`。若只供当前受信任工程使用，可在工程的 `.codex/config.toml` 配置。本地 STDIO 服务由 Codex 启动。 [Codex MCP 文档](https://learn.chatgpt.com/docs/extend/mcp?surface=cli)
