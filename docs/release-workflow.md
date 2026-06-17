# 闭源软件发布规范

[English](release-workflow.en-US.md) | 中文

这个仓库用于发布多个闭源软件的说明文档和二进制包。源码应保存在私有仓库，公开分发仓库只放文档和 GitHub Release 资产。

## 仓库结构

```text
README.md
README.en-US.md
products/
  product-slug/
    README.md
    README.en-US.md
docs/
  release-workflow.md
  release-workflow.en-US.md
SECURITY.md
SECURITY.en-US.md
```

每个软件使用独立的 `product-slug`，例如：

- `diadia-phone-pc-transfer`
- `another-product`

## Release 命名

多个软件共用一个分发仓库时，tag 必须带产品名，避免版本号冲突：

```text
diadia-phone-pc-transfer-v2026.06.17.14
another-product-v2026.07.01.1
```

Release 标题建议使用：

```text
diadia Phone PC Transfer v2026.06.17.14
```

## 资产命名

Windows x64 包：

```text
ProductName-win-x64.zip
SHA256SUMS.txt
```

如果同一个产品未来有 macOS、Linux、Android 或 iOS 包，继续加平台后缀：

```text
ProductName-macos-arm64.dmg
ProductName-linux-x64.AppImage
ProductName-android.apk
```

## 发布流程

1. 在私有源码仓库完成构建和测试。
2. 生成面向用户的压缩包或安装包。
3. 生成 `SHA256SUMS.txt`。
4. 在本分发仓库创建产品专属 tag。
5. 上传 release assets。
6. 更新产品中英文 README 中的当前版本、已知问题和下载入口。

## 稳定性要求

发布前至少验证：

- 程序能启动。
- 核心工作流能完整跑通。
- 压缩包里没有源码、符号文件、临时文件或调试日志。
- Windows 包不要包含 `.pdb`，除非明确用于调试版本。
- GitHub Release 中的 `Source code.zip` 只应包含本分发仓库文档。

## 闭源说明

闭源发布只能提高普通用户直接复制源码的难度，不能保证无法逆向。更高保护级别应在私有源码仓库中通过商业混淆、Native AOT、代码签名、授权校验等方案单独设计和验证。
