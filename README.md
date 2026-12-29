# DSH Go + PhoneAgent · iOS 16.1 TrollStore

此仓库用 GitHub Actions 构建单 App TIPA：DSH Go 负责任务规划与授权，PhoneAgent 只提供截图/OCR、HID 触摸和小窗/录屏能力。默认小窗优先，目标 App 创建小窗失败或持续全黑时才自动回退屏幕录制。

## 可复现构建

- dsh-Go 基线：`ccch1mneyyy/dsh-Go` 的 `v2.3.0`，提交 `6887ed0eb319a85e6316b33834aa3fe3e88939b0`。
- PhoneAgent 来源：`wind-peng/PhoneAgent-public-build`，提交 `2de90d9bead15b2ee8c9e276674a074a8d6a9d19`。
- 集成补丁以 xz 压缩文件保存；Actions 从 workflow 中固定的地址下载，并用 SHA-256 `2ed1823e9842a01b14e94ca6b6be95d4785231e4feea769f03cfaf7b1ea25439` 校验后应用。
- Actions 会检出固定基线、校验提交、应用补丁、编译 arm64 设备包、用 ldid 写入巨魔权限，然后上传 TIPA 并创建 Release。

构建只产生一个可安装的 `.app`；`PhoneAgentBroadcast.appex` 是同一个安装包内的 ReplayKit 画面扩展，不是第二个 PhoneAgent App。此专用版本不编译 CoreDevice、开发者镜像、LocalDevVPN、XCTest 或 PhoneRunner。

云端编译不等同于 iOS 16.1 真机验收；小窗创建、黑屏回退和 HID 行为仍需在目标设备上验证。
