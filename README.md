# PPT Robot

在 Windows 上整理本地 PowerPoint 文件。按文件名、目录或页内文字搜索，预览命中页面，收藏到任务空间，也可以查找内容完全相同的副本。

## 下载 0.5.14 测试版

[查看所有测试版本](https://github.com/realrobert41-blip/ppt-robot-releases/releases)

适用于 Windows 11 x64。无需登录 GitHub，选择一种方式即可。

| 版本 | 下载 | 使用方法 |
| --- | --- | --- |
| 安装版 | [Setup.exe，约 113 MiB](https://github.com/realrobert41-blip/ppt-robot-releases/releases/download/v0.5.14-m6-ui/PptRobot-0.5.14-m6-ui-Setup.exe) | 运行安装向导，按需选择登录时启动后台索引 |
| 便携版 | [portable.zip，约 166 MiB](https://github.com/realrobert41-blip/ppt-robot-releases/releases/download/v0.5.14-m6-ui/PptRobot-0.5.14-m6-ui-win-x64-portable.zip) | 完整解压，在 PptRobot 文件夹内运行 `PptRobot.App.exe` |

[全部发布文件和校验文件](https://github.com/realrobert41-blip/ppt-robot-releases/releases/tag/v0.5.14-m6-ui) · [提交问题](https://github.com/realrobert41-blip/ppt-robot-releases/issues/new)

请选择上表中的 EXE 或 ZIP。GitHub 自动生成的 Source code 压缩包只含发布说明。

**两个软件包均未进行代码签名。** Windows 可能提示未知发布者。请遵守所在组织的软件安装要求。可在 PowerShell 中运行 `Get-FileHash -Algorithm SHA256 文件路径` 核对下载文件。校验值不一致时请勿运行。

| 文件 | SHA-256 |
| --- | --- |
| Setup.exe | `c7f054638d729322a24d5daf1a8d929e1672ba0cdf5b72169536c38da53672f6` |
| portable.zip | `959fa69fb6c4ccf25bef0ddc0932cb6ea5653842db9f254cf4343a848adece5e` |

## 第一次使用

1. 在本地文件夹中准备几份 PPT 副本，启动程序后选择该文件夹并确认扫描。
2. 文件列表出现后，按 Ctrl+F 搜索文件名。等待内容解析完成后，再搜索幻灯片中的文字。传统 .ppt 文件目前仅支持文件级检索。
3. 选中文件后点击「快速预览」或按空格预览，用方向键翻页、加减键缩放、Esc 关闭。没有受支持的 PowerPoint 时可查看文本大纲。
4. 尝试收藏页面和查找重复文件。移动、改名和回收会影响磁盘文件，请保留备份并只用副本测试。便携版也会在当前用户目录写入本地索引和设置。

## 版本变化

0.5.14 重新划分搜索、文稿列表和预览区域，简化筛选与批量操作，包含整盘目录筛选修复和快速预览按钮。当前版本仍在进行多种 Office 环境、显示缩放和无障碍兼容性测试。

## 反馈

请在 [Issues](https://github.com/realrobert41-blip/ppt-robot-releases/issues) 中提供软件版本、Windows 和 Office 版本、显示缩放比例、复现步骤、预期及实际表现。提交反馈需要 GitHub 账号。反馈内容公开可见，请勿上传私人文稿、未脱敏截图、完整路径或原始日志。
