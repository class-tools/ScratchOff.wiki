**目前本程序仅支持 Windows 系统。** 

## Windows 系统安装

- 从 [Releases](https://github.com/class-tools/ScratchOff/releases) 下载对应您计算机操作系统架构的 `.exe` 二进制安装文件或 `.zip` 压缩文件。
  - 双击运行 `.exe` 文件即可安装 ScratchOff，安装完毕后，你可以在开始菜单 / 桌面找到程序的快捷方式，点击即可使用 ScratchOff。
  - 直接解压缩 `.zip` 文件到合适的目录下也可使用 ScratchOff。
- 使用 Git Clone 克隆仓库到本地。
  - 直接运行 `ScratchOff.py`，请安装 `pygame`、`pywin32`、`pillow` 包。
  - 使用 `compile.py` 无需任何包，但需要按照文件开头的方法配置环境变量，运行完成后到 `Releases` 文件夹中找到可执行文件。

**请确保使用目录的权限已经赋予主程序读写权限。**

## 关于 Linux 系统

现在我们在逐步添加对 Linux 系统的支持，从 v2.0.0 开始逐步添加对 Linux 系统的支持。

初步 Linux 系统支持顺序：Debian -> Ubuntu -> NOI Linux -> Fedora -> CentOS

预计 Debian 系在 2.0.x 完成支持，Fedora 系在 2.1.x 完成支持。