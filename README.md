# Alex Monitor

免费的 Windows 和 macOS 桌面监控工具，支持 CPU、内存、网速、电量和 LM 本地聊天。

## 按系统下载免费预览版

| 系统 | 下载 |
| --- | --- |
| Windows 11 x64 | [Windows 0.3.1 · ZIP](https://github.com/1161130889-cmyk/alex-monitor/releases/download/v0.1.0/Alex-Monitor-0.3.1-Windows-x64.zip) |
| macOS 14 或更新版本 · Apple 芯片 | [Mac 0.3.1 · ZIP](https://github.com/1161130889-cmyk/alex-monitor/releases/download/v0.1.0/Alex-Monitor-0.3.1-macOS-arm64.zip) |

两个版本都能独立显示系统状态。LM 聊天需要在本机安装 [Ollama](https://ollama.com/download) 和本地模型。请下载上表中的 ZIP，跳过 GitHub 自动生成的 Source code。

## Windows 0.3.1

升级前请退出旧版。将整个 ZIP 解压到新文件夹，双击 **Alex Monitor.exe**。程序自带 .NET 运行库。预览版尚未签名，Windows 可能提示无法验证发布者，请先确认下载来源。

- **调整面板**　拖动标题移动，拖动右下角缩放。右键可重命名、恢复默认大小，或在「显示组件」中选择 CPU、内存、电量、网速和 LM。
- **外观和显示**　右键打开「外观」选择透明背景或自定义配色。首次使用时其他窗口可以盖住面板。升级会保留原有设置，右键可取消置顶或自动隐藏。
- **找回面板**　开启「切换到其他应用时自动隐藏」后，单击系统托盘中的 Alex Monitor 图标即可恢复。看不到图标时，先点任务栏右下角的上箭头。
- **查看详情和聊天**　点击网速查看趋势和磁盘空间。打开 LM，点「刷新」选择本地模型。Ctrl+Enter 发送，Enter 换行。

Windows ZIP SHA-256：`9253ef59afa8ddd27fd662fa9875ac4bccc54eebd685dc700df0f701a3b86038`

## Mac 0.3.1

支持 Apple 芯片 Mac，系统要求为 macOS 14 或更新版本。升级时请先退出旧版，再打开新版本。

- **调整面板**　拖动右下角调整大小。右键可重命名、恢复默认大小，或在「显示组件」中选择 CPU、内存、电量、网速和 LM。
- **显示方式**　默认允许其他窗口盖住面板。右键可以置顶或开启「切换到其他应用时自动隐藏」。开启后，点 Mac 菜单栏里的仪表图标可找回面板。

Mac ZIP SHA-256：`3eb9f0e3f1dfec1e4874152b552bb57e73ef078f402dcde75e808ec4965f7b53`


- 桌面监控面板显示 CPU、内存、电池和网络，点击查看详情。
- LM 使用本机 Ollama。可以切换已安装的本地聊天模型并接着聊。
- 聊天记录默认不写入磁盘。

在上表下载 `Alex-Monitor-0.3.1-macOS-arm64.zip`，解压后打开。监控面板可独立运行，使用 LM 聊天需要安装并运行 Ollama。

这个预览包使用临时签名，尚未经过 Apple 公证。macOS 可能阻止启动。

### Mac 下载后首次打开

1. 从上方下载表 下载 **Alex-Monitor-0.3.1-macOS-arm64.zip**，在访达中解压，然后双击 **Alex Monitor Preview.app**。
2. 如果 macOS 提示无法验证开发者或无法检查恶意软件，关闭提示，然后打开  → **系统设置** → **隐私与安全性**。
3. 向下滚动到**安全性**，找到 **Alex Monitor Preview**，点**仍要打开**（英文系统为 **Open Anyway**）。按提示再次确认，必要时验证 Mac 的登录密码。
4. 如果找不到按钮，回到访达再尝试打开一次 App，然后返回这个设置页面。Apple 说明按钮通常会在尝试打开后保留约一小时。

请只对从本页下载且信任的副本进行上述确认。确认后，macOS 会为该应用保留例外。[Apple 官方说明](https://support.apple.com/zh-cn/102445)

## 本地聊天与反馈

在 Ollama 中安装本地聊天模型，例如运行 `ollama pull qwen3.5:4b`。下载模型需要联网。打开 LM，选择已安装的本地模型。Windows 版可点「刷新」更新列表，切换模型后可接着聊。

遇到问题可以[提交反馈](https://github.com/1161130889-cmyk/alex-monitor/issues)，请注明系统版本、程序版本和复现步骤。截图请遮挡个人信息。此仓库仅分发预览包和说明，应用源码未公开。
