# PPT Robot

在 Windows 上整理本地 PowerPoint 文件。按文件名、目录或页内文字搜索，预览命中页面，收藏到任务空间，也可以查找内容完全相同的副本。

## 下载 0.5.21 整盘扫描与侧栏预览修复版

适用于 Windows 11 x64，可免登录下载。仅供测试集验证，尚未通过完整公测验收。两个包均未签名，请遵守所在组织的软件安装要求，使用隔离测试环境和文稿副本。

| 版本 | 文件 | SHA-256 |
| --- | --- | --- |
| 安装版 | [Setup.exe](https://github.com/realrobert41-blip/ppt-robot-releases/releases/download/v0.5.21-sidebar-fix/PptRobot-0.5.21-sidebar-fix-Setup.exe) | 02edb3f96d2cc74f6f8c0a2475f1acbb67b1735c3ad281f94fa1d744ede1e700 |
| 便携版 | [portable.zip](https://github.com/realrobert41-blip/ppt-robot-releases/releases/download/v0.5.21-sidebar-fix/PptRobot-0.5.21-sidebar-fix-win-x64-portable.zip) | 9fae159cb2f6e8ac645dba76450086e60375479ac41c263bbbce210196e93686 |

[本版说明与校验文件](https://github.com/realrobert41-blip/ppt-robot-releases/releases/tag/v0.5.21-sidebar-fix) · [历史版本](https://github.com/realrobert41-blip/ppt-robot-releases/releases) · [提交问题](https://github.com/realrobert41-blip/ppt-robot-releases/issues/new)

下载后可用 PowerShell 的 Get-FileHash 核对 SHA-256。校验不一致时请勿运行。GitHub 自动生成的 Source code 压缩包不含应用程序。

## 第一次使用

1. 退出旧版程序及托盘中的后台进程。安装版运行向导，便携版完整解压后运行 PptRobot 文件夹中的 PptRobot.App.exe。两种版本都会在当前用户目录保存索引和设置。
2. 用「添加文件夹并扫描」选择文稿副本所在的目录，或从「整盘扫描」选择测试盘。文稿入库后可按 Ctrl+F 搜索文件名。搜索页内文字需等待正文索引完成，传统 .ppt 文件仅支持文件级检索。
3. 选中文稿，点击「快速预览」或按空格，用方向键翻页、加减键缩放、Esc 关闭。若提示 PowerPoint 正在使用，请先保存文稿并退出 PowerPoint，再点「重试原图」。
4. 移动、改名和回收会影响磁盘文件。请保留备份，仅使用副本测试。

## 版本变化

- 修正拼音首字母索引越界。文件名或目录名含“座”“鑫”等字时，扫描可继续，原始中文名称保留。
- 修正旧封面导致的预览错配。侧栏按当前文稿内容绘制，按文件、修订和页码匹配缓存。预览标题显示文件名，悬停可核对完整路径。复杂图表和母版请以 PowerPoint 原图为准。

## 反馈

请在 [Issues](https://github.com/realrobert41-blip/ppt-robot-releases/issues) 中提供软件版本、Windows 和 Office 版本、显示缩放比例、复现步骤、预期及实际表现。提交反馈需要 GitHub 账号。反馈内容公开可见，请勿上传私人文稿、未脱敏截图、完整路径或原始日志。
