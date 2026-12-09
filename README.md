# WinDirStat

WinDirStat（Windows Directory Statistics）是一款 Windows 平台的磁盘使用分析与清理工具。它可以扫描本地驱动器、文件夹、网络共享、MTP 设备，以及 S3、Azure Blob、WebDAV 等云存储，并通过可排序文件列表、文件类型统计和 treemap、sunburst、火焰图等可视化视图展示占用情况，帮助你定位大文件、重复文件并进行清理。

## 主要功能

- 多个驱动器或文件夹同时扫描，支持暂停、继续、刷新，以及提升权限后的 NTFS 加速扫描
- 云存储通过元数据列表扫描（不下载文件内容），显示逻辑大小并明确标记未完成的扫描
- 展示最大文件、文件类型、逻辑/物理大小、硬链接、空闲与未知空间，可视化视图可切换
- 按名称、大小、文件/文件夹类型、所有者搜索；支持路径、名称、大小、时间过滤与正则表达式
- 可配置哈希算法的重复文件检测，带云文件保护；稀疏哈希结果标记为「可能的重复文件」
- 查看文件与文件夹权限条目，按修改时间估算存储分层成本
- 监控文件系统变化；扫描结果可保存/加载为 CSV 或 JSON，也可从命令行导出扫描、重复项、权限报告
- 从 NTFS、exFAT、FAT 驱动器恢复已删除文件（需管理员权限，实际效果取决于元数据与文件数据是否仍存活）
- 打开、移动、删除文件，运行 Windows 清理工具、NTFS 压缩、硬链接去重与自定义清理命令
- 自定义布局、列、颜色、字体和工具栏，支持深色模式、便携设置、多语言及资源管理器集成

## 安装

推荐使用包管理器安装，便于后续更新：

- Microsoft Store：https://apps.microsoft.com/detail/9ph1gl95p3wf
- winget：`winget install -e --id WinDirStat.WinDirStat`（升级用 `winget upgrade`）
- Chocolatey：`choco install windirstat`
- Scoop：先 `scoop bucket add extras`，再 `scoop install extras/windirstat`

如需手动安装、便携版或旧版本，可前往 GitHub Releases：https://github.com/windirstat/windirstat/releases/latest 。不确定选哪个时，下载 **64 位 MSI 安装包**。

| 下载文件 | 适用场景 |
| --- | --- |
| WinDirStat-x64.msi | 现代 Intel/AMD 64 位 Windows（推荐） |
| WinDirStat-arm64.msi | ARM64 设备（如部分 Surface、骁龙笔记本） |
| WinDirStat-x86.msi | 旧版 32 位 Windows |
| MSIX bundle | 跨架构的商店式部署，系统自动选择合适包 |
| WinDirStat.zip / WinDirStat.7z | 便携使用，解压后运行对应架构的可执行文件 |

使用压缩包运行时不会自动启用便携设置：请在 Options → Settings → General → Run in portable mode 中开启，或将可执行文件改名为 `WinDirStat-portable.exe` 以强制使用同目录的 `.ini` 配置。记住的云凭证保存在 Windows 凭据管理器中，不会随 INI 文件一起携带。

## 使用

1. 在 Select Drives 中选择驱动器或 **Individual Folders**，可用添加按钮同时扫描多个文件夹；云存储通过 File → Select Cloud Storage 添加或选择连接。MTP 设备显示在 Individual Drives 下。
2. 仅在需要时勾选 **Scan for duplicate files**（哈希会增加文件读取）；直接云扫描只列元数据，不进行重复检测。全盘 NTFS 加速扫描请使用 File → Run Elevated。
3. 在 All Files 或 Largest Files 中排序查看，选中条目可在可视化图中定位；`Ctrl+F` 搜索，右键列头可增减字段，View 菜单切换图形。
4. 清理前先在资源管理器中核对文件，清理后刷新结果；用 File → Save Results To CSV/JSON 保存扫描快照。
5. 命令行导出：`/SaveTo`、`/SaveDupesTo`、`/SavePermsTo` 后接输出文件名与扫描目标，写入报告后退出；`/LoadFrom` 可重新打开已保存扫描。扫描不完整时即使已写出报告也会返回非零退出码。

## 下载与资源

- 百度网盘分享：https://pan.baidu.com/s/1XL_aJkthvoGdPdsaxkb09A?pwd=qxrw
- 提取码：qxrw
- 官网：https://windirstat.net/
- 源码仓库与 Releases：https://github.com/windirstat/windirstat
- 用户指南与参考：https://github.com/windirstat/windirstat/wiki
- 更新日志：CHANGELOG.md

> 安全提示：项目 popularity 较高，存在仿冒站点。请仅从官网、Microsoft Store、上述包管理器或官方 GitHub Releases 下载，避免过时或被篡改的安装包。

## 兼容性

支持 Windows 7、8、8.1、10、11，以及 Windows Server 2008 R2、2012、2012 R2、2016、2019、2022、2025。Store/MSIX 包需要 Windows 10 1809 或更高版本；旧系统请使用 MSI 安装包或便携压缩包。

## 许可与贡献

程序本体采用 GPL v3 或更高版本，部分源码使用更宽松的许可；Logo 采用 CC BY 3.0。欢迎通过回复 issue、开发源码或贡献翻译参与项目，详情见开发者与翻译贡献指南。
