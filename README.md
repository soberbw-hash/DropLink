# DropLink

从 iPhone 的「隔空投送」直接发照片、视频和文件给 Windows 电脑。手机不用另装应用，电脑端可以在托盘里等着收。

[核对网卡](docs/HARDWARE_COMPATIBILITY.md) · [下载升级包](https://github.com/soberbw-hash/DropLink/releases/latest) · [恢复原厂驱动](docs/DRIVER_RECOVERY.md) · [构建便携版](tools/portable/README.md)

> **先别急着下载。** 公开的 v1.0.1 ZIP 是 **Windows x64 升级包**，不是全新安装包。只有手上已经有 `DropLink.exe` 和完整 `runtime/` 的用户，才适合直接覆盖升级。首次使用请先看 [运行环境和许可](docs/LICENSES.md)。

## 先确认接收设备

DropLink 把一张专用 USB 无线网卡切到 WinUSB 接收模式。这张卡接收时不再负责上网，请提前接好网线，或准备另一张上网网卡。

![连接示意：手机投送给专用接收网卡，Windows 的普通网络走另一条线路](docs/readme/receiver-path.svg)

目前验证的是 **Realtek RTL8811CU**。在「设备管理器 → 网络适配器 → 属性 → 详细信息 → 硬件 ID」核对 `USB\VID_0BDA&PID_C811`。不要只按商品名判断兼容性；其他芯片和复合设备请看 [硬件清单](docs/HARDWARE_COMPATIBILITY.md)。

## 使用

| 电脑看这里 | 手机这样发 |
| --- | --- |
| <img src="docs/images/receiver.png" width="340" alt="等待接收、隔空投送名称、最近三次接收与打开文件夹入口"> | **①** 打开 `DropLink.exe`，按向导配置专用网卡，等左侧出现「等待接收」。<br><br>**②** 在 iPhone 选一张照片，点「分享 → 隔空投送」，选择窗口中央那台电脑。<br><br>**③** 核对发送请求，在电脑上点「接收」。完成后从「最近接收」或「打开文件夹」找到原文件。 |

## 日常使用与排查

- **换设备名或接收目录**：点右上角设置，修改隔空投送名称和保存位置。多人办公环境建议保留默认的逐次确认，不认识的请求可以拒绝。
- **不想一直开着窗口**：关窗选「留在后台」，也可以开启登录后在后台启动。要完全停止接收，从托盘退出。
- **只想清列表**：清空「最近接收」不删除已经保存的文件。
- **提示暂时无法接收**：点「查看原因」，确认只插着一张匹配的专用网卡，再重试。想改回普通 Wi-Fi 时，等传输结束后按 [恢复指南](docs/DRIVER_RECOVERY.md) 操作，保留驱动备份目录。

## 已有便携版如何升级

从托盘彻底退出，备份原目录。把升级 ZIP 解压到原 `DropLink.exe` 所在目录，替换同名文件，不要删掉 `runtime/`。用原快捷方式启动，再发一张照片验证。

<details>
<summary>开发与验证：Windows、.NET 10 SDK、Python 3.12</summary>

```powershell
dotnet build src/DropLink/DropLink.csproj -c Release
python -m unittest discover -s tests
dotnet run --project tests/EngineClientChecks
```

[WPF 界面](src/DropLink/MainWindow.xaml) · [接收流程](src/DropLink/ReceiverSession.cs) · [便携版打包](tools/portable/README.md) · [补丁说明](patches/README.md)

编译出界面不等于已经具备接收运行环境；完整投送还需兼容硬件和实际设备测试。第三方组件的分发限制见 [许可说明](docs/LICENSES.md)。

</details>
