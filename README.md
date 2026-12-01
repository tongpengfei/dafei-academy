# 大飞学园

**简体中文** · [English](README.en.md)

大飞学园是一款适合零基础学习编程的 AI 桌面应用。安装后即可编写、运行和调试程序，不必先研究复杂的开发环境。配置自己的大模型 API Key 后，就可以通过对话学习知识、完成练习，并在遇到问题时随时获得讲解。

除了内置教程，你还可以使用内置浏览器学习网上的教程和文章，或者直接打开本地文档、代码、PDF、图片和音视频资料。教程阅读、AI 对话、代码实践、网页学习和本地资料都在同一个工作空间中，无需在多个工具之间来回切换。

## 下载

| 系统 | 当前公开版本 |
| --- | --- |
| macOS Apple 芯片 | [下载 0.1.4](https://github.com/tongpengfei/dafei-academy/releases/download/v0.1.4/DaFeiAcademy-0.1.4-macOS-arm64.dmg) |
| Windows x64 | [下载 0.1.0](https://github.com/tongpengfei/dafei-academy/releases/download/v0.1.0/DaFeiAcademy-Setup-0.1.0-x64.exe) |

[查看全部版本](https://github.com/tongpengfei/dafei-academy/releases)

### macOS 首次打开

将应用拖入「应用程序」文件夹。如果系统提示应用已损坏，请在「终端」运行以下命令，然后重新打开应用。

```bash
xattr -dr com.apple.quarantine /Applications/DaFeiAcademy.app
```

## 从安装到开始学习

1. 安装并打开大飞学园。
2. 在设置中配置大模型 API Key。
3. 选择教程开始学习，或打开网页、本地资料自由学习。
4. 直接在应用中编写并运行代码，遇到问题就继续提问。

## 语言支持

| 用途 | 支持的语言 |
| --- | --- |
| 应用界面 | 简体中文、英文 |
| 编程学习 | C、C++、Python、Go |
| 视频字幕和配音（0.1.4） | 简体中文、英文、日语、韩语、德语、法语、西班牙语、葡萄牙语（巴西） |

0.1.4 的网页和本地视频都可以切换原声或译文配音，并独立选择原文字幕、译文字幕或双语对照。各平台可下载的版本见上方。

## 主要功能

- 阅读教程，并通过对话继续提问和练习
- 安装后直接编写、运行和调试程序，减少开发环境带来的上手负担
- 配置大模型 API Key，使用 AI 讲解知识、分析问题并辅助练习
- 使用内置浏览器学习网上的教程和文章
- 打开本地文档、代码、PDF、图片和音视频资料继续学习
- 在网页、本地文件和教程中选中内容后随时提问
- 在聊天中直接运行代码和交互式 HTML 内容
- 在右侧工作区编写、运行和调试 C、C++、Python、Go 等语言
- 预览 Markdown、图片、音视频、PDF、HTML 等常用内容
- 在右侧工作区使用浏览器、文件、代码和临时问答，并按需放大
- 支持语音输入、文本朗读、数学公式和代码高亮
- 保存学习进展，帮助长期持续学习

## 产品截图

### 完整教程，按章节持续学习

![系统教程与课程目录](assets/screenshots/02-course-library.png)

### AI 带着学，讲解、提问和练习自然衔接

![AI 带着学习与临时提问](assets/screenshots/01-dialog-learning.png)

### 聊天中直接运行代码和交互内容

![交互式讲解与可视化](assets/screenshots/04-interactive-visualization.png)

### 右栏代码工作区，边学边写、运行和调试

![教程与代码运行工作区](assets/screenshots/06-code-run.png)

### C、C++、Python、Go 多语言项目

![多语言代码项目](assets/screenshots/05-multilanguage-workspace.png)

### B 站视频片段讲解

以吴恩达的《机器学习》为例，在视频上右键选择「讲解当前片段」，可以在临时问里看讲解，也可以加入对话。

![B 站吴恩达机器学习课程，视频右键菜单中的片段讲解](assets/screenshots/07-bilibili-video-explanation.png)

### YouTube 视频讲解、配音和字幕

右键选择「讲解当前片段」，可以在临时问里看讲解，也可以加入对话。

![YouTube 视频右键菜单，展开「讲解当前片段」](assets/screenshots/09-youtube-video-explanation.png)

在「播放语言」里切换原声或译文配音。字幕可以单独切换，下面展示中英双语字幕。

![YouTube 视频右键菜单，展开「播放语言」](assets/screenshots/10-youtube-playback-language.png)

![YouTube 微型 3D 打印视频，开启中英双语字幕](assets/screenshots/08-youtube-video-translation.png)

### 记录自己的学习进展

![学习进展](assets/screenshots/03-learning-progress.png)

## 隐私

本地项目和文件保存在设备上。使用 AI 讲解、字幕翻译或在线配音等功能时，相关内容会发送给对应的服务处理。

## 当前阶段

项目仍在持续开发中，功能和界面会不断完善。
