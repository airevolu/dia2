# diadia Phone PC Transfer User Guide

English | [中文](README.md)

diadia Phone PC Transfer is a Windows desktop tool for transferring files between a phone and a PC over the same local network.

## Download

Latest Windows package:

[Diadia.PhonePcTransfer-win-x64.zip](https://github.com/airevolu/dia2/releases/latest/download/Diadia.PhonePcTransfer-win-x64.zip)

Current migrated release: `v2026.06.17.14`

## Start the App

1. Download `Diadia.PhonePcTransfer-win-x64.zip`.
2. Extract it to a stable folder, for example `D:\Apps\DiadiaPhonePcTransfer`.
3. Double-click `DiadiaPhonePcTransfer.exe`.
4. If Windows Firewall asks whether to allow local network access, allow access on private networks.

## Transfer from Phone to PC

1. Connect the phone and PC to the same Wi-Fi or local network.
2. Open the Windows app and start receiving.
3. Scan the QR code with your phone.
4. In the phone web page, select photos, videos, voice memo files, or other files and upload them.
5. After upload succeeds, the Windows app shows the transfer record and saves the file to the configured receive folder.

## Transfer from PC to Phone

1. In the Windows app, add files to send.
2. Select one or more files.
3. The app shows a PC-to-phone QR code.
4. Scan it with your phone, then download individual files or all files as a zip.

## FAQ

### The phone cannot open the QR page

- Make sure the phone and PC are on the same local network.
- Make sure the Windows app is still running.
- Make sure Windows Firewall allows `DiadiaPhonePcTransfer.exe` on private networks.
- If the PC uses a VPN, proxy, or virtual network adapter, switch the local IP in the app or temporarily disable the related network tool.

### Upload shows failed

- First make sure you are using `v2026.06.17.14` or a newer version.
- Make sure the receive folder exists and is writable.
- Try a simple folder path, such as `C:\Users\<your user name>\Documents\diadia\PhonePcTransfer`.
- If it still fails, report the file type, file size, app version, and a screenshot.

### Why is the zip not a single exe only?

The current Windows package is a reduced-file package. The main application uses .NET single-file publishing, but WPF/.NET still requires a few native DLL files. Language files and bundled phone-side IPA files are also kept as external resources for stability.

## Version Notes

- `v2026.06.17.14`: Stable reduced-file release. Obfuscation is paused to fix false upload failures.
- `v2026.06.17.13`: Not recommended. Phone uploads may be reported as `SAVE_FAILED`.
- `v2026.06.17.12`: Not recommended. The QR page may fail to open.

