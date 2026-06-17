# diadia Phone PC Transfer 使用说明

[English](README.en-US.md) | 中文

diadia Phone PC Transfer 是一个 Windows 桌面工具，用于在手机和电脑之间通过同一局域网传文件。

## 下载

最新版 Windows 包：

[Diadia.PhonePcTransfer-win-x64.zip](https://github.com/airevolu/dia2/releases/latest/download/Diadia.PhonePcTransfer-win-x64.zip)

当前迁移发布版本：`v2026.06.17.14`

## 启动

1. 下载 `Diadia.PhonePcTransfer-win-x64.zip`。
2. 解压到一个固定文件夹，例如 `D:\Apps\DiadiaPhonePcTransfer`。
3. 双击 `DiadiaPhonePcTransfer.exe`。
4. 如果 Windows 防火墙提示是否允许局域网访问，选择允许专用网络。

## 手机传电脑

1. 电脑和手机连接同一个 Wi-Fi 或同一个局域网。
2. 打开电脑端软件，点击一键开启接收。
3. 手机扫码打开网页。
4. 在手机网页中选择照片、视频、语音或文件并上传。
5. 上传成功后，电脑端会显示传输记录，文件会保存到设置里的接收目录。

## 电脑传手机

1. 在电脑端点击添加要发送的文件。
2. 选择一个或多个文件。
3. 软件会显示电脑传手机二维码。
4. 手机扫码后可下载单个文件，或下载全部文件的 zip。

## 常见问题

### 手机扫码打不开

- 确认手机和电脑在同一个局域网。
- 确认电脑端软件仍在运行。
- 确认 Windows 防火墙允许 `DiadiaPhonePcTransfer.exe` 访问专用网络。
- 如果电脑开了 VPN、代理、虚拟网卡，尝试在软件里切换本机 IP，或暂时关闭相关网络工具。

### 上传显示失败

- 先确认使用的是 `v2026.06.17.14` 或更新版本。
- 确认接收目录存在并可写。
- 尝试换一个简单路径，例如 `C:\Users\<你的用户名>\Documents\diadia\PhonePcTransfer`。
- 如果仍失败，请反馈文件类型、文件大小、软件版本和错误截图。

### 压缩包里为什么不只有一个 exe

当前 Windows 包是少文件发布：主程序是 single-file，但 WPF/.NET 仍需要少量 native DLL，语言文件和内置手机端 IPA 也作为外部资源保留。这是为了兼顾稳定性和文件数量。

## 版本说明

- `v2026.06.17.14`：稳定版少文件发布，暂停混淆，修复手机上传误报失败。
- `v2026.06.17.13`：不建议使用，手机上传可能误报 `SAVE_FAILED`。
- `v2026.06.17.12`：不建议使用，扫码页面可能打不开。
