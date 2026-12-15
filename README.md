<h1 align="center">DropLink</h1>

<p align="center">从 iPhone 直接隔空投送到 Windows。手机不用装 App，电脑可以在后台收文件。</p>

<p align="center"><a href="https://github.com/soberbw-hash/DropLink/releases/latest">下载升级包</a>　·　<a href="docs/HARDWARE_COMPATIBILITY.md">核对网卡</a>　·　<a href="docs/DRIVER_RECOVERY.md">恢复驱动</a></p>

## 先看你能不能用

- **已经有便携版**：确认原目录内有 `DropLink.exe` 和 `runtime/`，再下载 Windows x64 升级包。
- **第一次安装**：目前公开下载的只有升级包，不含完整无线运行环境，不能单独用它首次安装。[查看分发说明](docs/LICENSES.md)
- **接收设备**：需要一张专用 USB 无线网卡，已验证 RTL8811CU（`0BDA:C811`）。电脑可用另一张网卡或有线网络上网。

## 从手机发一张照片

1. 打开 `DropLink.exe`，按向导配置接收网卡，等电脑显示「等待接收」。
2. 在 iPhone 照片里选中图片，点 **分享 → 隔空投送 → 电脑名称**。
3. 在电脑上确认接收，再点 **打开文件夹** 查看照片。

<p align="center"><img src="docs/images/receiver.png" width="426" alt="DropLink 显示等待接收的电脑名称和收件目录"></p>

默认每次都要确认。自己的电脑可在设置里打开「自动接收」和「登录后在后台启动」，关窗口时选「留在后台」。

## 怎么更新

先从托盘退出。把升级 ZIP 解压到原 `DropLink.exe` 所在目录，允许替换同名文件，用原快捷方式启动。原来的设置、接收记录和文件会保留。

<details>
<summary>开发环境、构建与测试</summary>

## 开发

Windows 界面使用 C# 和 WPF，接收引擎使用 Python。开发环境需要 .NET 10 SDK 和 Python 3.12。

```powershell
dotnet build src/DropLink/DropLink.csproj -c Release
python -m unittest discover -s tests
dotnet run --project tests/EngineClientChecks
```

[构建与打包](tools/portable/README.md) · [第三方许可](docs/LICENSES.md)

</details>
