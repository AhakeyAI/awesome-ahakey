<a id="top"></a>

<p align="center">
  <a href="#zh-cn"><strong>简体中文</strong></a> ·
  <a href="#en"><strong>English</strong></a>
</p>

---

<a id="zh-cn"></a>

<h1 align="center">🌟 Awesome AhaKey</h1>

<p align="center">
  <strong>AhaKey 社区项目、workflow、SDK demo、自定义 HEX 与二创展示入口</strong>
</p>

<p align="center">
  Community Projects · Workflows · SDK Demos · Custom HEX · Tutorials · Showcases
</p>

<p align="center">
  <a href="https://github.com/AhakeyAI/protocol"><img alt="developer-kit" src="https://img.shields.io/badge/Developer%20Kit-BLE%20%2B%20SDK-26A69A"></a>
  <a href="https://github.com/AhakeyAI/desktop"><img alt="desktop" src="https://img.shields.io/badge/Desktop-Official-5C6BC0"></a>
  <a href="https://github.com/orgs/AhakeyAI/discussions"><img alt="discussion" src="https://img.shields.io/badge/Discuss-GitHub%20Discussions-orange"></a>
  <a href="https://github.com/AhakeyAI/awesome-ahakey"><img alt="awesome" src="https://img.shields.io/badge/Awesome-AhaKey-43A047"></a>
</p>

---

## Awesome AhaKey 是什么？

`awesome-ahakey` 是 AhaKey 社区项目展示仓库。

它用于收录围绕 AhaKey 产生的：

* 第三方客户端
* 小工具和实用脚本
* AI coding workflow
* SDK demo
* 自定义 HEX 玩法
* 按键、拨杆、灯光、OLED 二创
* 使用教程和安装指南
* 桌面 setup、演示视频和社区 showcase
* Claude、Cursor、Codex 等工具集成

如果你基于 AhaKey 做了一个独立项目，不一定需要直接合并进官方 `desktop` 或 `protocol` 仓库。
你可以把它提交到这里，让更多用户看到、学习和 Fork。

---

## 和其他仓库的关系

| 仓库                                                             | 用途                   | 适合什么内容                                |
| -------------------------------------------------------------- | -------------------- | ------------------------------------- |
| [`desktop`](https://github.com/AhakeyAI/desktop)               | 官方桌面客户端              | 官方客户端 bug fix、功能改进、客户端源码贡献            |
| [`protocol`](https://github.com/AhakeyAI/protocol)             | AhaKey Developer Kit | BLE 协议、SDK、examples、自定义 HEX 构建说明      |
| [`awesome-ahakey`](https://github.com/AhakeyAI/awesome-ahakey) | 社区项目展示               | 第三方项目、workflow、SDK demo、自定义 HEX 玩法、教程 |
| [`firmware`](https://github.com/AhakeyAI/firmware)             | 官方固件说明               | 官方固件 release notes、升级说明、兼容性说明         |
| [`Discussions`](https://github.com/orgs/AhakeyAI/discussions)  | 想法讨论                 | 不确定是否适合提交时，先讨论                        |

简单理解：

```text
官方客户端改动 → desktop
协议 / SDK / examples 改动 → protocol
独立项目 / workflow / SDK demo / 自定义 HEX 玩法 → awesome-ahakey
官方固件版本说明 → firmware
不确定 → Discussions
```

---

## 收录分类

### Clients / 第三方客户端

社区开发的桌面客户端、原生客户端、替代界面或控制工具。

适合：

* macOS / Windows 第三方客户端
* BLE 连接工具
* 设备状态查看工具
* 配置工具
* 本地控制面板

---

### Tools / 工具与实用脚本

围绕 AhaKey 的调试工具、检查工具、辅助脚本、转换工具等。

适合：

* BLE 调试工具
* 日志查看工具
* 配置导入 / 导出工具
* 图片 / 像素图转换工具
* 烧录辅助脚本
* 快捷键生成工具

---

### Workflows / AI 编程工作流

围绕 Claude、Cursor、Codex、Kimi 等 AI coding 工具的 workflow、preset、脚本和使用方式。

适合：

* Claude Code workflow
* Cursor workflow
* Codex workflow
* 自动批准 / 手动批准流程
* 语音输入到 prompt 的流程
* AI 状态同步玩法
* 一键触发常用开发动作

#### 微信输入法语音工作流（Windows）

把 X1 的语音键变成微信输入法的语音触发器。实测识别质量、上屏速度与智能整理（自动去口头语、断句加标点）全面优于本地模型和 Win+H 方案，且触发走输入法全局快捷键，不依赖桌面客户端常驻运行。

- 作者：CuteSamurai24
- 项目链接：https://github.com/AhakeyAI/desktop/issues/59（含三种语音方案实测对比）
- 适配设备：AhaKey X1（Windows）
- 项目类型：workflow / 教程
- 是否需要烧录 HEX：否
- 是否仍兼容官方桌面端：是（把 Key1 改回原绑定即可切回）
- 使用说明：
  1. 安装微信输入法，确认其语音快捷键为 Ctrl+Shift+Win（默认值）
  2. 在 AhaKey Studio 中将 Key1 绑定为 Ctrl+Shift+Win 组合并写入键盘
  3. 轻点语音键即触发微信语音输入：边说边出字、自动整理，无需按住
- 备注：四个模式槽可绑同一快捷键，与官方语音方案可随时互切

---

### SDK Demos / SDK 示例项目

基于 [`protocol`](https://github.com/AhakeyAI/protocol) 中 AhaKey Developer Kit 做出的 SDK demo。

适合：

* 按键 demo
* 拨杆 demo
* 灯光 demo
* OLED demo
* 状态同步 demo
* 自定义命令 demo
* 自定义 HEX 构建 demo

---

### Custom HEX Projects / 自定义 HEX 玩法

开发者基于 AhaKey Developer Kit 构建的自定义 HEX 项目。

适合：

* 改按键逻辑
* 改拨杆行为
* 改灯效
* 改 OLED 显示
* 做自己的 AI 状态提示
* 做自己的桌面交互玩法

> 用户自己构建的 HEX 是自定义开发者固件，不等同于 AhaKey 官方固件。
> 请不要将自定义 HEX 描述为官方固件，也不要冒充官方发布版本。

---

### Button / Toggle / Light / OLED Remixes

围绕 AhaKey X1 硬件交互资源做的二创展示。

适合：

* 四个按键的新玩法
* 拨杆的新工作流
* 灯条 / RGB 状态反馈
* OLED 像素图、状态页、小动画
* 按键 + 拨杆 + 灯光 + 屏幕联动

---

### Tutorials / 教程与指南

帮助新用户或开发者上手 AhaKey 的文章、教程、安装笔记、构建说明。

适合：

* 使用教程
* 安装教程
* SDK 上手教程
* 自定义 HEX 构建教程
* BLE 协议开发教程
* 视频教程
* 常见问题整理

---

### Showcases / 展示与案例

社区用户的截图、桌面布局、演示视频、项目案例和精选内容。

适合：

* 桌面 setup
* 使用场景展示
* 视频 demo
* 图文案例
* 用户故事
* 极客玩法展示
* 非敏感硬件二创，例如外壳、键帽、支架、桌面摆放方案

---

### Integrations / 生态集成

AhaKey 与 AI 编程工具、编辑器、自动化工具或其他生态的连接。

适合：

* Claude 集成
* Cursor 集成
* Codex 集成
* Kimi 集成
* VS Code / JetBrains / Terminal 工具集成
* 自动化平台集成
* 本地 Agent / MCP / 脚本联动

---

## 推荐项目格式

如果你想提交自己的项目，建议准备这些信息：

```md
### 项目名称

一句话介绍这个项目。

- 作者：
- 项目链接：
- 适配设备：
- 适配 SDK / 协议版本：
- 项目类型：第三方客户端 / 工具 / workflow / SDK demo / 自定义 HEX / 教程 / showcase
- 是否需要烧录 HEX：
- 是否仍兼容官方桌面端：
- 截图 / 视频：
- 使用说明：
- License：
```

示例：

```md
### AhaKey OLED Agent Status Demo

一个基于 AhaKey Developer Kit 的 OLED 状态显示 demo，用于显示 AI coding agent 当前状态。

- 作者：your-github-id
- 项目链接：https://github.com/your-name/ahakey-oled-agent-status
- 适配设备：AhaKey X1
- 适配 SDK / 协议版本：AhaKey Developer Kit v0.1.x
- 项目类型：SDK demo / 自定义 HEX
- 是否需要烧录 HEX：是
- 是否仍兼容官方桌面端：是，保留官方通信能力
- 截图 / 视频：链接
- 使用说明：见项目 README
- License：Apache-2.0
```

---

## 什么内容适合提交？

适合提交到 `awesome-ahakey`：

* 独立第三方客户端
* 小工具、脚本、自动化工具
* AI coding workflow
* SDK demo
* 自定义 HEX 玩法展示
* 按键 / 拨杆 / 灯光 / OLED 二创
* 教程、文章、视频
* 桌面 setup
* 非敏感硬件二创展示
* 生态集成项目

不适合提交到 `awesome-ahakey`：

* 官方完整固件源码
* PCB layout
* Gerber
* BOM
* 生产测试资料
* 供应链资料
* 未经授权的受控资料
* API Key、Token、私钥或个人隐私文件
* 无来源说明的第三方代码或资源
* 冒充 AhaKey 官方固件、官方客户端或官方发布版本的项目

如果你的项目涉及生产级硬件资料、底层固件深度调试或特殊合作，请先提交：

👉 [`Hardware Source Access Program`](https://ahakey.com/cn/hardware-source)

---

## 如何提交？

### 方式一：Pull Request

推荐方式：

```text
Fork 本仓库
→ 新建分支
→ 在合适分类下添加你的项目
→ 提交 Pull Request
→ 等待维护者 Review
```

PR 建议标题：

```text
add: oled agent status demo
add: cursor workflow preset
add: custom hex button remix
docs: add SDK build tutorial
```

### 方式二：先发 Discussion

如果你不确定项目适不适合收录，可以先发到：

👉 [`AhaKey Discussions`](https://github.com/orgs/AhakeyAI/discussions)

我们可以先讨论项目定位，再决定是否收录到 `awesome-ahakey`。

---

## 收录原则

我们更倾向收录：

* 能被别人复用的项目
* 有清楚 README 的项目
* 有截图、视频或 demo 的项目
* 对 AhaKey 用户有启发的 workflow
* 对 SDK、协议或桌面端生态有帮助的项目
* 尊重开源许可证和第三方版权的项目

我们可能暂时不收录：

* 没有说明用途的项目
* 无法判断来源的代码
* 只包含二进制文件、没有说明的项目
* 明显不可运行但没有标注状态的项目
* 可能误导用户认为是官方固件或官方客户端的项目
* 存在安全、隐私或授权风险的内容

---

## 贡献者认可

AhaKey 对贡献的回报，不只是“感谢”和“署名”。

被收录到 `awesome-ahakey` 的项目，有机会获得：

* 作者署名
* 项目展示
* 社区推荐
* 官网 / 社群 / 周报展示机会
* **AhaKey Maker** 等社区称号
* 优先参与软件、SDK、新功能或新产品内测的机会

这些权益不是自动兑换，也不是固定承诺，而是 AhaKey 对长期、高质量贡献者的优先支持和认可。

---

## License

本仓库主要用于收录和展示社区项目。

* `awesome-ahakey` 仓库中的列表、说明和文档，遵循本仓库 `LICENSE` 文件。
* 被收录项目的代码、文档、图片和资源，仍然归原作者所有，并遵循其原项目许可证。
* 如果你的项目没有明确 License，其他人不应默认认为它可以被自由复制、商用或再分发。
* 请不要提交你无权公开的代码、图片、素材、固件、硬件资料或第三方资源。

---

<p align="right"><a href="#top">↑ Back to top</a></p>

---

<a id="en"></a>

<h1 align="center">🌟 Awesome AhaKey</h1>

<p align="center">
  <strong>Community projects, workflows, SDK demos, custom HEX builds, and showcases for AhaKey</strong>
</p>

<p align="center">
  Community Projects · Workflows · SDK Demos · Custom HEX · Tutorials · Showcases
</p>

<p align="center">
  <a href="https://github.com/AhakeyAI/protocol"><img alt="developer-kit" src="https://img.shields.io/badge/Developer%20Kit-BLE%20%2B%20SDK-26A69A"></a>
  <a href="https://github.com/AhakeyAI/desktop"><img alt="desktop" src="https://img.shields.io/badge/Desktop-Official-5C6BC0"></a>
  <a href="https://github.com/orgs/AhakeyAI/discussions"><img alt="discussion" src="https://img.shields.io/badge/Discuss-GitHub%20Discussions-orange"></a>
  <a href="https://github.com/AhakeyAI/awesome-ahakey"><img alt="awesome" src="https://img.shields.io/badge/Awesome-AhaKey-43A047"></a>
</p>

---

## What is Awesome AhaKey?

`awesome-ahakey` is the community showcase repository for AhaKey.

It collects projects and resources built around AhaKey, including:

* third-party clients
* tools and utility scripts
* AI coding workflows
* SDK demos
* custom HEX projects
* button, toggle, light, and OLED remixes
* tutorials and setup guides
* desk setups, demo videos, and community showcases
* Claude, Cursor, Codex, and editor integrations

If you built an independent project around AhaKey, it may not need to be merged into the official `desktop` or `protocol` repository.
You can submit it here so more users can discover, learn from, and fork it.

---

## Relationship with other repositories

| Repository                                                     | Purpose                         | Best for                                                                    |
| -------------------------------------------------------------- | ------------------------------- | --------------------------------------------------------------------------- |
| [`desktop`](https://github.com/AhakeyAI/desktop)               | Official desktop client         | Official client bug fixes, features, and source contributions               |
| [`protocol`](https://github.com/AhakeyAI/protocol)             | AhaKey Developer Kit            | BLE protocol, SDK, examples, and custom HEX build docs                      |
| [`awesome-ahakey`](https://github.com/AhakeyAI/awesome-ahakey) | Community project showcase      | Third-party projects, workflows, SDK demos, custom HEX showcases, tutorials |
| [`firmware`](https://github.com/AhakeyAI/firmware)             | Official firmware documentation | Official firmware release notes, update instructions, compatibility notes   |
| [`Discussions`](https://github.com/orgs/AhakeyAI/discussions)  | Idea discussion                 | Start here if you are not sure where your idea belongs                      |

Simple rule:

```text
Official client changes → desktop
Protocol / SDK / examples changes → protocol
Independent projects / workflows / SDK demos / custom HEX showcases → awesome-ahakey
Official firmware version notes → firmware
Not sure → Discussions
```

---

## Sections

### Clients

Community-built desktop clients, native clients, alternative interfaces, and control tools.

Good fits:

* macOS / Windows third-party clients
* BLE connection tools
* device status viewers
* configuration tools
* local control panels

---

### Tools

Debugging tools, inspectors, helper scripts, converters, and other utilities around AhaKey.

Good fits:

* BLE debugging tools
* log viewers
* config import / export tools
* image / pixel-art converters
* flashing helper scripts
* shortcut generation tools

---

### Workflows

Workflows, presets, scripts, and usage patterns around Claude, Cursor, Codex, Kimi, and other AI coding tools.

Good fits:

* Claude Code workflows
* Cursor workflows
* Codex workflows
* auto-approval / manual-approval flows
* voice-to-prompt flows
* AI status sync behaviors
* one-key development actions

#### WeChat Input Method Voice Workflow (Windows)

Turn the X1 voice key into a trigger for WeChat IM voice input. In real-world testing, its recognition quality, live-streaming transcription, and smart cleanup (auto punctuation & filler-word removal) clearly outperform both the built-in local model and Win+H — and since it goes through the IM global hotkey, the desktop client doesn't even need to keep running.

- Author: CuteSamurai24
- Link: https://github.com/AhakeyAI/desktop/issues/59 (side-by-side comparison of the three voice options)
- Device: AhaKey X1 (Windows)
- Type: workflow / tutorial
- Requires custom HEX: no
- Still compatible with the official desktop client: yes (rebind Key1 to switch back anytime)
- How to use:
  1. Install WeChat IM and confirm its voice hotkey is Ctrl+Shift+Win (default)
  2. In AhaKey Studio, bind Key1 to the Ctrl+Shift+Win combo and write to the keyboard
  3. Tap the voice key to start/stop WeChat voice input with live text and auto cleanup
- Note: all four mode slots can share the same binding

---

### SDK Demos

SDK demos built with the AhaKey Developer Kit in [`protocol`](https://github.com/AhakeyAI/protocol).

Good fits:

* button demos
* toggle demos
* light demos
* OLED demos
* status sync demos
* custom command demos
* custom HEX build demos

---

### Custom HEX Projects

Custom HEX projects built by developers using the AhaKey Developer Kit.

Good fits:

* custom button logic
* custom toggle behavior
* custom LED effects
* custom OLED display
* AI status indicators
* custom desktop interaction behaviors

> User-built HEX files are custom developer firmware and are not official AhaKey firmware.
> Please do not describe custom HEX files as official firmware or use them to impersonate official releases.

---

### Button / Toggle / Light / OLED Remixes

Remixes around AhaKey X1 hardware interaction resources.

Good fits:

* new four-button behaviors
* new toggle workflows
* LED / RGB status feedback
* OLED pixel art, status pages, and simple animations
* button + toggle + light + OLED interactions

---

### Tutorials

Articles, guides, setup notes, onboarding materials, and videos that help users or developers get started.

Good fits:

* usage tutorials
* installation guides
* SDK onboarding guides
* custom HEX build guides
* BLE protocol development tutorials
* video tutorials
* FAQ notes

---

### Showcases

Screenshots, desk setups, demo videos, project cases, and community highlights.

Good fits:

* desk setups
* use-case demos
* video demos
* written case studies
* user stories
* geeky experiments
* non-sensitive hardware remixes such as cases, keycaps, stands, and desk setups

---

### Integrations

Connections between AhaKey and AI coding tools, editors, automation tools, or other ecosystems.

Good fits:

* Claude integrations
* Cursor integrations
* Codex integrations
* Kimi integrations
* VS Code / JetBrains / terminal integrations
* automation platform integrations
* local agent / MCP / script integrations

---

## Recommended project format

If you want to submit your project, please prepare:

```md
### Project Name

One-sentence description.

- Author:
- Project link:
- Supported device:
- SDK / protocol version:
- Project type: third-party client / tool / workflow / SDK demo / custom HEX / tutorial / showcase
- Requires HEX flashing:
- Compatible with official desktop client:
- Screenshots / video:
- Usage notes:
- License:
```

Example:

```md
### AhaKey OLED Agent Status Demo

An OLED status display demo based on AhaKey Developer Kit for showing the current AI coding agent state.

- Author: your-github-id
- Project link: https://github.com/your-name/ahakey-oled-agent-status
- Supported device: AhaKey X1
- SDK / protocol version: AhaKey Developer Kit v0.1.x
- Project type: SDK demo / custom HEX
- Requires HEX flashing: Yes
- Compatible with official desktop client: Yes, official communication is preserved
- Screenshots / video: link
- Usage notes: see project README
- License: Apache-2.0
```

---

## What should be submitted here?

Good fits for `awesome-ahakey`:

* independent third-party clients
* tools, scripts, and automation utilities
* AI coding workflows
* SDK demos
* custom HEX showcases
* button / toggle / light / OLED remixes
* tutorials, articles, and videos
* desk setups
* non-sensitive hardware remix showcases
* ecosystem integration projects

Not a good fit for `awesome-ahakey`:

* full official firmware source
* PCB layout
* Gerber
* BOM
* production test materials
* supply-chain materials
* unauthorized controlled materials
* API keys, tokens, private keys, or personal files
* third-party code or assets without source information
* projects that impersonate official AhaKey firmware, clients, or releases

If your project involves production-grade hardware materials, low-level firmware collaboration, or special partnership, please start with:

👉 [`Hardware Source Access Program`](https://ahakey.com/cn/hardware-source)

---

## How to submit

### Option 1: Pull Request

Recommended flow:

```text
Fork this repository
→ Create a branch
→ Add your project under the right section
→ Open a Pull Request
→ Wait for maintainer review
```

Suggested PR titles:

```text
add: oled agent status demo
add: cursor workflow preset
add: custom hex button remix
docs: add SDK build tutorial
```

### Option 2: Start a Discussion first

If you are not sure whether your project fits, start a discussion first:

👉 [`AhaKey Discussions`](https://github.com/orgs/AhakeyAI/discussions)

We can discuss the project direction before listing it in `awesome-ahakey`.

---

## Curation principles

We prefer projects that:

* are reusable by other users
* have a clear README
* include screenshots, videos, or demos
* provide useful AhaKey workflows or ideas
* help the SDK, protocol, or desktop ecosystem
* respect open-source licenses and third-party copyright

We may not list projects that:

* do not explain their purpose
* contain code with unclear origin
* only provide unexplained binary files
* claim to be complete but are not runnable
* may mislead users into thinking they are official firmware or official clients
* contain security, privacy, or authorization risks

---

## Contributor recognition

AhaKey rewards contribution with visibility, trust, early product access, and influence — not just “thanks” or “credit”.

Projects listed in `awesome-ahakey` may receive:

* author credit
* project visibility
* community recommendation
* website / community / newsletter showcase opportunities
* community titles such as **AhaKey Maker**
* early access opportunities for software, SDK, new features, or new products

These benefits are not automatic guarantees. They are ways for AhaKey to support long-term, high-quality contributors.

---

## License

This repository mainly lists and showcases community projects.

* Lists, descriptions, and documentation in `awesome-ahakey` follow this repository's `LICENSE`.
* Listed projects remain owned by their original authors and follow their own project licenses.
* If a listed project does not have a clear license, do not assume it can be freely copied, used commercially, or redistributed.
* Please do not submit code, images, assets, firmware, hardware materials, or third-party resources that you do not have permission to publish.

---

<p align="right"><a href="#top">↑ Back to top</a></p>
