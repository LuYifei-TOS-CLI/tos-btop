# btop for TerraMaster TOS

使用 `btop` 在终端查看 CPU、内存、存储、网络和进程。上游开发者为 aristocratos，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载与 TNAS 架构对应的 Deb（`amd64` 对应 x86_64，`arm64` 对应 aarch64）及 SHA256SUMS。核对摘要后，在应用中心手动安装。 [TOS 包 Releases](https://github.com/LuYifei-TOS-CLI/tos-btop/releases)

打开界面后可通过菜单切换监控视图，按 `q` 退出。

```sh
btop
```

## 隐私与来源

程序读取本机系统计数器和当前用户有权限查看的进程信息。本地监控读取网络接口的统计量，并在终端显示。

可以通过应用中心卸载命令。TOS 安装包使用上游发布的 Linux 可执行文件，按 soarpkgs 版本清单校验 SHA-256，并随包提供许可证。 [上游项目](https://github.com/aristocratos/btop) · [二进制发行](https://github.com/aristocratos/btop/releases/tag/v1.4.8)
