# Windows 常用目录定义

本文整理微软 Windows Known Folders（已知文件夹）文档中与应用安装、应用数据和用户文件有关的目录。表中的路径为 Windows 的默认值或常见位置，实际路径取决于系统、当前用户和重定向设置。

## 应用安装目录

| 用途 | Known Folder ID | 默认或常见路径 |
| --- | --- | --- |
| 整机安装的传统桌面程序 | `FOLDERID_ProgramFiles` | `%ProgramFiles%`，在 64 位 Windows 上由 64 位进程读取时通常为 `C:\Program Files` |
| 64 位 Windows 上的 32 位桌面程序 | `FOLDERID_ProgramFilesX86` | `%ProgramFiles(x86)%`，通常为 `C:\Program Files (x86)` |
| 当前用户安装的桌面程序 | `FOLDERID_UserProgramFiles` | `%LOCALAPPDATA%\Programs`，安装器可选择其他位置 |
| Windows 部署的 MSIX 应用包 | 由 Windows 的包部署系统管理 | 默认包卷的存储位置为 `C:\Program Files\WindowsApps`，系统也支持在其他卷上创建包存储位置 |

## 应用数据目录

| 用途 | Known Folder ID | 默认路径 |
| --- | --- | --- |
| 整机范围的应用数据，例如共享配置 | `FOLDERID_ProgramData` | `%ProgramData%`，通常为 `C:\ProgramData` |
| 当前用户在这台电脑上的设置、缓存和本地数据 | `FOLDERID_LocalAppData` | `%LOCALAPPDATA%`，默认展开为 `%USERPROFILE%\AppData\Local` |
| 当前用户的漫游应用数据，例如支持漫游的配置 | `FOLDERID_RoamingAppData` | `%APPDATA%`，默认展开为 `%USERPROFILE%\AppData\Roaming` |

打包应用也可以通过 `ApplicationData` API 获取自己的本地设置、数据目录和缓存目录。

## 用户文件目录

| 用途 | Known Folder ID | 默认路径 |
| --- | --- | --- |
| 文档 | `FOLDERID_Documents` | `%USERPROFILE%\Documents` |
| 下载 | `FOLDERID_Downloads` | `%USERPROFILE%\Downloads` |
| 桌面 | `FOLDERID_Desktop` | `%USERPROFILE%\Desktop` |

## 安装位置和数据位置

桌面应用的安装器决定程序位置，应用代码和设置决定它的数据位置。把程序安装到 `D:\application` 后，它仍可能继续使用 `%LOCALAPPDATA%` 或 `%APPDATA%`。像 Docker 数据盘和 Maven 依赖库这样的数据，可以通过各自的配置指向 `D:\appdata` 下的子目录。

Windows 对 MSIX 应用按包卷管理安装位置。切换默认包卷会改变支持该设置的新应用包的安装位置。单个应用的设置、缓存或下载位置由应用使用的存储接口或自身设置决定。

## 微软文档

- [KNOWNFOLDERID 常量与默认路径](https://learn.microsoft.com/zh-cn/windows/win32/shell/knownfolderid)
- [MSIX 应用包的安装位置和运行时行为](https://learn.microsoft.com/zh-cn/windows/msix/desktop/desktop-to-uwp-behind-the-scenes)
- [存储和检索应用数据](https://learn.microsoft.com/zh-cn/windows/apps/design/app-settings/store-and-retrieve-app-data)
