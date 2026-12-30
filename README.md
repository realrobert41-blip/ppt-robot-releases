# PPT Robot

在 Windows 上整理本地 PowerPoint 文件。按文件名、目录或页内文字搜索，预览命中页面，收藏到任务空间，也可以查找内容完全相同的副本。

## 下载 0.5.19 整盘扫描与按页预览测试版

适用于 Windows 11 x64，可免登录下载。仅供测试集验证，尚未通过完整公测验收。两个包均未签名，请遵守所在组织的软件安装要求，使用隔离测试环境和文稿副本。

| 版本 | 文件 | SHA-256 |
| --- | --- | --- |
| 安装版 | [Setup.exe](https://github.com/realrobert41-blip/ppt-robot-releases/releases/download/v0.5.19-discovery-preview/PptRobot-0.5.19-discovery-preview-Setup.exe) | 31a98abe582cc92de28539a970eaa5142543fddc7de196ead4abedd3ffea083e |
| 便携版 | [portable.zip](https://github.com/realrobert41-blip/ppt-robot-releases/releases/download/v0.5.19-discovery-preview/PptRobot-0.5.19-discovery-preview-win-x64-portable.zip) | fc354b169b8f872a3292a386d8eb4459ae49327f796fd3789262f1115f50c120 |

[本版说明与校验文件](https://github.com/realrobert41-blip/ppt-robot-releases/releases/tag/v0.5.19-discovery-preview) · [历史版本](https://github.com/realrobert41-blip/ppt-robot-releases/releases) · [提交问题](https://github.com/realrobert41-blip/ppt-robot-releases/issues/new)

下载后可用 PowerShell 的 Get-FileHash 核对 SHA-256。校验不一致时请勿运行。GitHub 自动生成的 Source code 压缩包不含应用程序。

## 第一次使用

1. 退出旧版程序及托盘中的后台进程。安装版运行向导，便携版完整解压后运行 PptRobot 文件夹中的 PptRobot.App.exe。两种版本都会在当前用户目录保存索引和设置。
2. 用「添加文件夹并扫描」选择文稿副本所在的目录，或从「整盘扫描」选择测试盘。文稿入库后可按 Ctrl+F 搜索文件名。搜索页内文字需等待正文索引完成，传统 .ppt 文件仅支持文件级检索。
3. 选中文稿，点击「快速预览」或按空格，用方向键翻页、加减键缩放、Esc 关闭。若提示 PowerPoint 正在使用，请先保存文稿并退出 PowerPoint，再点「重试原图」。
4. 移动、改名和回收会影响磁盘文件。请保留备份，仅使用副本测试。

## 版本变化

0.5.19 将文件发现和正文索引分开。多级目录中的文稿分批入库，停止后保留已提交的结果，重新扫描从根目录开始。扫描会跳过系统目录、重解析点及已排除目录。遇到无法读取的路径会提示数量。

快速预览可在正文索引完成前调用桌面版 PowerPoint，按需生成当前页和相邻页的原图。可用时先显示内嵌封面或本地图文简化预览，复杂图表和母版可能与原稿不同。文字大纲默认折叠。

## 反馈

请在 [Issues](https://github.com/realrobert41-blip/ppt-robot-releases/issues) 中提供软件版本、Windows 和 Office 版本、显示缩放比例、复现步骤、预期及实际表现。提交反馈需要 GitHub 账号。反馈内容公开可见，请勿上传私人文稿、未脱敏截图、完整路径或原始日志。
