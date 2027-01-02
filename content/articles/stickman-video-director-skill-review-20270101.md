---
title: "Stickman Video Director 详细评测：给 AI Agent 一句主题，做出带旁白字幕的火柴人动画"
date: "2027-01-01"
updated: "2027-01-02"
category: "评测"
tags: ["Stickman Video Director", "Agent Skill", "AI视频", "无脸频道", "Claude Code", "Codex", "开源工具", "AI工具评测"]
description: "不装视频软件、不用 After Effects，把一份 Skill 装进 AI Agent，就能把主题或文章导成带旁白、字幕和音效的火柴人动画。这篇把 25 种风格、Model Engine 与 Code Engine 的成本差异、官方提示词模板、发布套件与许可边界逐项核清。"
---

![Stickman Video Director 封面：发一条消息，AI 剪出火柴人动画](https://raw.githubusercontent.com/zlinke-zhao/zlinke/main/docs/images/stickman-cover.jpg)

想做一条不用真人出镜的讲解视频，通常要在「交月费给在线模板站」和「自己打开剪辑软件一点点拼」之间二选一。

Stickman Video Director 给了第三种做法：它不是视频软件，而是一份装在 AI Agent（Claude Code、Codex 等）里的 Skill（技能包）。你发一条消息说明主题，Agent 先交出脚本、分镜和开头 20 秒样片，确认后再把素材、动画、配音、字幕、音效一路做完。

三个基本判断：

- **能做什么**：25 种火柴人风格，横屏 16:9 / 竖屏 9:16，脚本、配音、字幕、音效一体；成片后还能顺手生成封面缩略图、标题、简介与置顶评论。
- **要什么配置**：官方 FAQ 明确不需高端 GPU、不需自己写代码；Skill 本身本地最低显存 0 GB。图像与配音侧工具要求未给统一数字，标注待核实。
- **花多少钱**：Skill 为 MIT 开源免费；Agent 订阅、视频模型额度、第三方图像与配音 API 另计。

功能、风格、模式与许可部分取自项目官方 README、FAQ 与 2027 年 1 月 1 日的 GitHub 公开数据，非本机实测；第九节为 2027 年 1 月 2 日在本机 WorkBuddy 中的完整安装与 20 秒样片实测。

---

## 一、什么是 Skill，它怎么工作

Skill 可以理解成写给 AI Agent 的操作规程。装好之后，Agent 读到 `SKILL.md` 就知道按什么风格写脚本、如何拆镜头、怎么给旁白与字幕对时间轴，不必每次从零教起。

完整流程分三步：

1. **一句话进**：主题、一个模糊念头、新闻链接或整篇文章都可以。
2. **先审再出**：Agent 提炼冲突、写 3 秒钩子、出故事大纲与配音计划，按选定风格给你开头 20 秒带声音的样片；认可后再自动准备素材、写代码、渲染全片。
3. **局部修改 + 发布套件**：不满意的段落可单独让 Agent 改，通过的部分保留；最后让它一并产出缩略图、标题、简介、置顶评论。

![官方 README 的 B1 Minimal Line Art 风格预览帧](https://raw.githubusercontent.com/zlinke-zhao/zlinke/main/docs/images/stickman-style-b1.jpg)

---

## 二、两种模式：A 花视频额度，B 花已有 Agent 额度

这是全项目最该看懂的设计。同一个导演，两条生产路线：

| 维度 | A · Model Engine | B · Code Engine |
|---|---|---|
| 概念 | 提示词和分镜送进视频生成模型，直接渲染连贯片段 | 先生成分层视觉素材，再写代码在本地做动画、合成与渲染 |
| 特点 | 自然流畅的运动、电影感灯光，画面张力强 | 角色一致性稳定（素材复用），时间轴与布局精确可控、便于本地微调 |
| 适合谁 | 有 Google Flow、平价视频 API 或自托管视频模型，主打视觉冲击的短视频创作者 | 已有 Codex / Claude Code 订阅，想把富余的编程额度用起来、不愿另买视频点数的人 |
| 工作流 | 确认脚本与风格后，可手动生成各场景，或让 Agent 操作浏览器生成、拼接并加字幕音频 | 确认脚本与 20 秒样片后，Agent 自动完成素材、代码、动画、字幕、音频与本地渲染 |
| 产出 | 分镜脚本 + 场景提示词 +（完整视频） | 分层素材库（角色 / 场景 / 道具）+ 完整视频 |
| 成本 | 消耗视频模型点数，长片与重抽成本明显上升 | 不消耗视频模型点数，用现有 Agent 额度与基础图像/TTS 工具 |

![Model Engine 与 Code Engine 两种模式对比图](https://raw.githubusercontent.com/zlinke-zhao/zlinke/main/docs/images/stickman-modes-chart.jpg)

官方建议：最接近示例效果的搭配是 A 模式配 Google Flow，B 模式配 Codex；B 模式的全部演示视频都由 Codex 完成。也可以换 Claude Code 或其他能读写文件、执行命令的 Agent，效果随模型能力与工具配置变化。

---

## 三、25 种风格全清单

| A · Model Engine（10 种） | B · Code Engine（15 种） |
|---|---|
| A1 Classic Black & White | B1 Minimal Line Art |
| A2 Modern Pop | B2 Colorful Hand-Drawn |
| A3 Prehistoric Cave | B3 Retro TV |
| A4 Cozy Storytelling | B4 Survival Thriller |
| A5 Historical Cartoon | B5 Avatar Explainer |
| A6 Amber Noir | B6 Meme Story Animation |
| A7 Rubber Hose Animation | B7 Pixel Theater |
| A8 Studio Ghibli | B8 Greek Mythology |
| A9 Voxel Sandbox | B9 Whiteboard Animation |
| A10 Paper Stop Motion | B10 Slice of Life |
| — | B11 Mind Games |
| — | B12 Parallax Animation |
| — | B13 Deadpan History |
| — | B14 Day-by-Day Survival |
| — | B15 Storybook Economics |

（README 另列 B16 Coming soon，尚未发布。）

---

## 四、它怎么避免「一眼模板」

官方把短视频叙事方法直接写进了 Skill 流程，而不是让 Agent 把文字逐句配图：

- **3 秒钩子**：把开场句改写成视觉矛盾或悬念，减少划走。
- **视觉隐喻**：把抽象概念变成具体画面（焦虑画成越转越小的仓鼠轮，疲惫画成 1% 电量条）。
- **节奏与停顿**：按喜剧节奏安排反应镜头、停顿与音效提示。

发布套件（Thumbnail & Publishing Kit）可在成片后一条命令触发，输出与视觉风格一致的封面、标题、描述与置顶评论。

---

## 五、官方上手模板

### 安装

把下面这段发给你的 AI Agent（第一次使用时它也会自检缺什么工具）：

```text
Help me install this skill:
https://github.com/doorlessai/stickman-video-director

After installation, read SKILL.md and tell me you're ready.
```

### A 模式起步

```text
Use Model Engine (A) to turn the following topic or text into a stickman video:
[Enter a topic, paste your text, or describe your idea]

Requirements: 16:9 landscape, style A3 "Prehistoric Cave." Start with a 30-second video.

First, give me a story outline, an audio plan, and a storyboard.
After I approve them, provide self-contained video generation prompts for each scene.
```

### B 模式起步

```text
Use Code Engine (B) to turn the following topic or article into an engaging stickman video:
[Paste an article, a news story, or a link, or describe your topic]

Requirements: 16:9 landscape, 8 minutes, style B1 "Minimal Line Art," with voiceover, captions, and sound effects.

First, check that the local tools for image generation and rendering are set up. Then provide a complete script and a preview of the opening 20 seconds with audio.
After I approve both, automatically prepare all assets, write the code, and render the complete video locally.
```

### 发布套件

```text
Create a thumbnail, video title, description, and pinned comment for the video we just made, using the approved visual style.
```

---

## 六、和按月收费的无脸视频 SaaS 对比

| 对比项 | 无脸视频 SaaS | Stickman Video Director |
|---|---|---|
| 费用 | 常见 30–60 美元/月订阅 | Skill 免费，按 Agent 与素材工具另计 |
| 脚本 | 自己写或套模板 | 主题、链接或文章交给 Agent 提炼大纲、钩子与分镜 |
| 视觉重复度 | 模板痕迹通常较重 | 每条按脚本重新分镜与排节奏，25 种风格 |
| 角色一致性 | 取决于模板与模型 | B 模式素材复用，较稳定；A 模式可附火柴人参考图 |
| 局部修改 | 多靠重做 | 让 Agent 只改不满意的一段 |
| 上手门槛 | 打开网页即用 | 需先安装并会用 AI Agent |

---

## 七、硬件、花费与许可边界

- **硬件**：FAQ Q7 明确「不用写动画代码，也不用买高端 GPU」。A 模式走在线视频平台，B 模式由 Agent 写代码在本地渲染，电脑性能影响出片速度，不是决定因素。Skill 本身本地最低显存 0 GB；B 模式配合的图像生成与 TTS 工具各自显存要求未给统一数字，标注待核实。
- **费用分层**：Skill 本体 MIT 免费，可用于个人与商业项目；但 AI Agent 订阅（Codex / Claude Code）、第三方图像或配音 API、以及 A 模式的 Google Flow 等视频额度都另有成本。
- **发布与变现**：成片归你，可发布与变现；是否通过 YouTube YPP 或 TikTok 创作者奖励计划由各平台按频道整体情况决定，并需遵守平台对 AI 生成内容的规则。

---

## 八、常见问题

**Q：真的 100% 免费吗？**
Skill 免费且无订阅，但所连接的服务（Agent 计划、图像/语音 API、视频模型点数）各有收费。

**Q：怎么保持角色前后一致？**
B 模式先做角色素材再全片复用；A 模式建议附一张火柴人参考图并在后续片段沿用。

**Q：没有现成脚本能做吗？**
可以。一个点子、新闻链接或整篇博客都能交给 Agent，由它写 3 秒钩子、故事结构与配音提示。

**Q：需要编程或视频剪辑经验吗？**
不需要自己写代码，也不需要 After Effects；但要会装并指挥 AI Agent。

---

## 九、本机实测：在 WorkBuddy 里跑出 20 秒中文样片

2027 年 1 月 2 日，我把这份 Skill 实际装进本机 WorkBuddy，并做出一条中文 20 秒样片。测试环境：Windows、RTX 4060 Laptop 8GB、Node.js 22.23.4、npm 10.9.9、Git 2.55、FFmpeg（含 libx264/AAC）、Python 3.13.14。画面由本机 FFmpeg 逐帧渲染，旁白由在线语音合成 edge-tts 生成。

### 1. 安装与环境准备

按官方稀疏检出命令只取 Skill 目录，耗时约 4 分钟，仓库下载量 1.5 GB；Skill 目录 `skills/directing-stickman-videos` 本身 **812.1 MB、2,957 个文件**，主要是示例视频和参考图。实体放在 `E:\AI\MyData\WorkBuddy\stickman-skill\repo`，再用 NTFS 目录链接挂到 `C:\Users\zlinke\.workbuddy\skills\directing-stickman-videos`，WorkBuddy 可正常识别。

```sh
git clone --depth 1 --filter=blob:none --sparse https://github.com/doorlessai/stickman-video-director.git repo
git -C repo sparse-checkout set skills/directing-stickman-videos
```

环境体检 `node scripts/autopilot.mjs doctor` 结果：Node、FFmpeg、FFprobe、字体通过；Canvas 与 Sharp 缺失；无 Gemini API Key、无 Whisper（均可选）。随后运行 B9 风格的准备命令：

```sh
node scripts/autopilot.mjs setup --style B9 --install
```

23.1 秒完成，装好 `@napi-rs/canvas`、`sharp` 与私有 Python 环境（29 MB，含 Pillow）。默认私有环境落在 `C:\Users\zlinke\.local\share\directing-stickman-videos\runtime-v1`，已按 E 盘规则迁至 `E:\AI\MyData\WorkBuddy\stickman-skill\runtime-v1` 并建目录链接，体检复跑全部通过。

### 2. 踩到的三个坑

| # | 现象 | 原因与处理 |
|---|---|---|
| 1 | `EISDIR: illegal operation on a directory, read` | `validate` / `preview` 必须传 `project.json` 文件路径，直接传项目文件夹会报错 |
| 2 | `B1 principal picture inactive for over 2.5s` | 内置质检要求画面主体每 2.5 秒内有可见动作；每个会动的图层须显式写 `id` 与 `motion: {role, reason}`，并配足够密度的关键帧。仓库自带的 `examples/b1/project.json` 在本版运行时下同样未通过这一关 |
| 3 | `B1 caption preset invalidated` | 默认手写字库缺中文字形；需在 `project.json` 声明 `caption_override: {"kind": "language_fallback", "language": "zh-CN", "reason": "..."}` 并指定 `captionFont: "C:/Windows/Fonts/msyh.ttc"`，同时保留预设字号 |

### 3. 20 秒样片的实际产出

用 `edge-tts`（zh-CN-XiaoxiaoNeural，语速 +12%）生成 19.416 秒中文旁白；手写一个 B1 风格、1280×720、30fps 的 `project.json`，含 5 个镜头、9 条字幕、12 个带 `motion` 声明的动画图层。

| 步骤 | 命令 | 实测耗时 |
|---|---|---|
| 工程校验 | `node scripts/autopilot.mjs validate <project.json> --seconds 20` | 0.54 秒，返回 `valid: true`、`duration: 19.916` |
| 预览渲染 | `node scripts/autopilot.mjs preview <project.json> --seconds 20` | 13.4 秒 |

产物 `output/preview.mp4`：**19.933 秒、1280×720、30fps、H.264 + AAC、1,305,174 字节（1.30 MB）**，附带 `preview.srt`、`preview.vtt`、接触表 `preview-contact-sheet.png` 与 `preview-report.json`。抽帧检查第 1.5 / 6 / 10.5 / 18 秒，中文标题与字幕、手绘火柴人与道具均正常显示。

![本机实测 20 秒中文样片第 6 秒画面](https://raw.githubusercontent.com/zlinke-zhao/zlinke/main/docs/images/stickman-sample-frame.jpg)

### 4. 实测结论与边界

能出片，画面和中文排版也可用于科普短片，但「发一条消息就拿到成片」把门槛说低了：Agent 需要会写分镜 JSON、会按质检报错逐轮修正，这套活交给 WorkBuddy 或 DuMate 自行迭代最合适；从未用过 Agent 的读者，第一关多半卡在工具链与格式校验上。本次样片的报告仍标 `visual_acceptance: pending_independent_review`、`delivery_ready: false`，属于技术跑通，发布前需人工看画面、听配音并核对字幕时序。

---

## 写在最后

项目 2026 年 8 月 3 日开仓，截至 2027 年 1 月 1 日为 15,977 Star、2,617 Fork，MIT 协议，最新版本 v2026.12.30.1 发布于 2026 年 12 月 30 日。

本文为个人整理的使用观察，不代表任何公司立场。功能、风格清单、模式差异与硬件口径取自官方公开文档（核对日期 2027-01-01），非本机实测；第九节的 WorkBuddy 安装与 20 秒样片为 2027-01-02 本机实测，属技术跑通，成片质量仍需人工审看。
