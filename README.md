# PPT Robot

在 Windows 上整理本地 PowerPoint 文件。按文件名、目录或页内文字搜索，预览命中页面，收藏到任务空间，也可以查找内容完全相同的副本。

## 下载 0.5.17 搜索优化版（测试集验证）

仅供 Windows x64 测试环境使用，尚未通过完整公测验收，程序未签名。请在隔离环境中使用文稿副本。两个版本任选其一。

| 类型 | 直接下载 | SHA-256 |
| --- | --- | --- |
| 安装版 | [Setup.exe](https://github.com/realrobert41-blip/ppt-robot-releases/releases/download/v0.5.17-m7-search/PptRobot-0.5.17-m7-search-Setup.exe) | 956032887690a3c189563ae1dbbe371d3bf8f05a0cfc0b499eb3630fad08b5c2 |
| 便携版 | [portable.zip](https://github.com/realrobert41-blip/ppt-robot-releases/releases/download/v0.5.17-m7-search/PptRobot-0.5.17-m7-search-win-x64-portable.zip) | 29412477ba4ac398a2f41de0fc1970e2cf2edc88faa1c009b207774750326931 |

[本次验证重点及校验文件](https://github.com/realrobert41-blip/ppt-robot-releases/releases/tag/v0.5.17-m7-search) · [历史版本](https://github.com/realrobert41-blip/ppt-robot-releases/releases)

便携版请完整解压后运行 PptRobot.App.exe。请勿下载 GitHub 自动生成的 Source code 压缩包。

## 上一版 0.5.15 测试版

[查看所有测试版本](https://github.com/realrobert41-blip/ppt-robot-releases/releases)

适用于 Windows 11 x64。无需登录 GitHub，选择一种方式即可。

| 版本 | 下载 | 使用方法 |
| --- | --- | --- |
| 安装版 | [Setup.exe，约 113 MiB](https://github.com/realrobert41-blip/ppt-robot-releases/releases/download/v0.5.15-m6-drive-preview/PptRobot-0.5.15-m6-drive-preview-Setup.exe) | 运行安装向导，按需选择登录时启动后台索引 |
| 便携版 | [portable.zip，约 166 MiB](https://github.com/realrobert41-blip/ppt-robot-releases/releases/download/v0.5.15-m6-drive-preview/PptRobot-0.5.15-m6-drive-preview-win-x64-portable.zip) | 完整解压，在 PptRobot 文件夹内运行 `PptRobot.App.exe` |

[全部发布文件和校验文件](https://github.com/realrobert41-blip/ppt-robot-releases/releases/tag/v0.5.15-m6-drive-preview) · [提交问题](https://github.com/realrobert41-blip/ppt-robot-releases/issues/new)

请选择上表中的 EXE 或 ZIP。GitHub 自动生成的 Source code 压缩包只含发布说明。

**两个软件包均未进行代码签名。** Windows 可能提示未知发布者。请遵守所在组织的软件安装要求。可在 PowerShell 中运行 `Get-FileHash -Algorithm SHA256 文件路径` 核对下载文件。校验值不一致时请勿运行。

| 文件 | SHA-256 |
| --- | --- |
| Setup.exe | `f36e84d828713bf252f771be0e5e31dec521401d89c232bbd862832ebc8aebb2` |
| portable.zip | `430631a5203ab03d60ffed38534e6f32ec2f00a2189bbc35bb291c24c81d8d48` |

## 第一次使用

1. 在本地文件夹中准备几份 PPT 副本，启动程序后选择该文件夹并确认扫描。
2. 文件列表出现后，按 Ctrl+F 搜索文件名。等待内容解析完成后，再搜索幻灯片中的文字。传统 .ppt 文件目前仅支持文件级检索。
3. 选中文件后点击「快速预览」或按空格预览，用方向键翻页、加减键缩放、Esc 关闭。可从「整盘扫描」菜单直接选择本地盘符。没有高清图时优先尝试简化预览，无法绘制时显示文本大纲。
4. 尝试收藏页面和查找重复文件。移动、改名和回收会影响磁盘文件，请保留备份并只用副本测试。便携版也会在当前用户目录写入本地索引和设置。

## 版本变化

0.5.15 新增整盘扫描菜单、文稿列表分页和 PPTX 本地图文简化预览。高清页面尚未生成时可先查看简化布局，复杂图表和母版可能与原稿不同。当前版本仍在进行多种 Office 环境、显示缩放和无障碍兼容性测试。

## 反馈

请在 [Issues](https://github.com/realrobert41-blip/ppt-robot-releases/issues) 中提供软件版本、Windows 和 Office 版本、显示缩放比例、复现步骤、预期及实际表现。提交反馈需要 GitHub 账号。反馈内容公开可见，请勿上传私人文稿、未脱敏截图、完整路径或原始日志。
