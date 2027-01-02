---
title: "Concat 详细评测：改文字稿就能剪视频的开源编辑器，显卡不需要、模型下载一次就离线"
date: "2027-01-02"
updated: "2027-01-02"
category: "评测"
tags: ["Concat", "开源视频剪辑", "AI字幕", "CapCut替代", "MCP", "本地部署", "AI工具评测"]
description: "免费无水印的跨平台视频编辑器：删文字稿即剪画面、长视频转竖屏 Shorts、逐词字幕与声音克隆，按需下载离线模型，内置 50 个 MCP 工具。附本机 20 秒中文样片无头剪辑实测与三个真实踩坑，Star 31,541（2027-01-02）。"
---

![Concat 封面：不用显卡的开源剪辑，字幕素材全在电脑里跑](https://raw.githubusercontent.com/zlinke-zhao/zlinke/main/docs/images/cover-08-concat.jpg)

这是「把 AI 装进自己电脑」系列第 8 篇的详细版。公众号发了速览和实测结论，这里把功能清单、系统要求、模型体积、MCP 接法与本机完整实测过程写全。

## 一、三个基本判断

- **能做什么**：Windows / macOS / Linux / Android 全平台的开源视频编辑器，把语音转写成文字稿，删文字就剪画面；还能做长转短、逐词动态字幕、声音克隆、抠背景、按节拍剪，并内置 MCP 服务让 AI Agent 直接剪辑。
- **要什么配置**：Windows 64 位 Intel / AMD，4 GB 内存起步（4K 建议 16 GB），**显卡不需要**，500 MB 磁盘空间；暂不支持 ARM 版 Windows、iPhone 与 iPad。
- **花多少钱**：完全免费，无水印、无广告、无账号、无订阅，AGPL-3.0 开源；部分 AI 模型首次使用需下载 78 MB 到约 1.1 GB，下载后离线可用。

版本口径：v0.2.15（2026-12-27 发布），Star 31,541，仓库创建于 2026-08-25，核对日期 2027-01-02（GitHub API）。功能、系统要求与模型体积取自官方 README 与 concatapp.com 指南，**非本机实测**；第九节为**本机实测**。

## 二、功能清单（按使用场景分）

**改文字即剪辑**：自动转写视频里说的话，删词或删句就同步剪掉对应画面；一键清理停顿与「嗯、啊」之类口头禅。

**长转短**：自动找出能独立成篇的片段，转成竖屏短视频，配字幕并自动把人物留在画框内。

**字幕**：逐词跟随语音的卡拉 OK / 高亮 / 弹跳样式；字幕行就地编辑，支持 SRT 导入导出。

**画面与声音**：按歌曲节拍排素材；文字转语音与从一小段录音克隆声音；人声从音乐或噪声里分离并单独调音量；人物 / 物体抠图、绿幕与关键帧遮罩；画质增强（最高 2K）与防抖。

**排版与导出**：350+ 文字样式、120+ 字体（含中文）、150+ 效果 / 滤镜 / 转场；入出场与循环动画、关键帧与变速曲线、25 种音频效果；多轨无限轨道与磁性时间线；最高 4K 60 fps，H.264 / HEVC / AV1、10-bit 与透明视频；可导入 CapCut 工程、整文件夹导入、保存模板。

## 三、AI 模型首次下载体积

| 功能 | 首次下载 | 说明 |
|---|---|---|
| 自动字幕 | 78 MB – 488 MB | 模型越大越准确 |
| 演播级声音与声音克隆 | 约 1.1 GB | 按需下载 |
| 人物抠图 | 15 MB | |
| 物体抠图 | 179 MB | |
| 智能画笔 | 40 MB | |
| 画质增强 | 5 MB | |

![Concat AI 模型首次下载体积](https://raw.githubusercontent.com/zlinke-zhao/zlinke/main/docs/images/08-models.jpg)

官方系统要求页还提示：机器跑得吃力时，把预览清晰度设成 Half 或 Quarter，导出仍保持全画质。

## 四、官方系统要求

| 项目 | 最低 / 推荐 |
|---|---|
| 系统 | Windows 64 位（Intel / AMD）、macOS 12+（流畅 13.4+）、Android 8+；Linux 支持 x86_64 与 ARM |
| 内存 | 4 GB；4K 视频建议 16 GB |
| 处理器 | 任意 64 位，流畅编辑建议 6 核以上 |
| 显卡 | 不需要（有较新的独显或核显即可） |
| 磁盘 | 500 MB（另留视频素材空间，每多装一个 Concat 约 3 GB） |
| 暂不支持 | ARM 版 Windows、iPhone、iPad |

## 五、和会员制剪辑工具比

| 对比项 | 常见在线 / 会员制工具 | Concat |
|---|---|---|
| 费用与水印 | 部分功能要会员，可能带水印 | 免费，无水印、无广告、无订阅 |
| 离线 | 多数需联网校验或云端算力 | 剪辑导出离线；AI 模型下载一次后也离线 |
| 改文字剪视频 | 要手工对时间线 | 删文字稿即剪画面 |
| 工程互通 | 各自封闭 | 可导入 CapCut 工程，跨 Windows / macOS / Linux / Android 同格式 |
| Agent 接入 | 一般没有 | 内置 MCP 服务与 JSON-RPC API |

## 六、给 AI Agent 接上 MCP

Concat 安装包自带 MCP Server，不用另装组件。官方给出的客户端配置：

```json
{
  "mcpServers": {
    "concat": {
      "command": "C:\\Program Files\\Concat\\concat.exe",
      "args": ["--mcp"]
    }
  }
}
```

命令行支持 `--project <目录>`、`--software`、`--mcp [auto|window|headless]`、`--schema`、`--version`、`--smoke`、`--smoke-export <CLIP>`、`--whisper-cpu`。

`--mcp` 有两种模式：`window` 通过已打开窗口的自动化服务操作（窗口需在「Settings > Automation > Scripts and apps」开启），更安全；`headless` 自己起引擎，无需开窗口。默认 `auto`。两种模式下 Agent 都只写自己的项目，不会覆盖你正在窗口里编辑的那个；每个 Concat 进程会用 `concat.lock` 锁住打开的项目目录。

权限边界：默认只允许写用户 home 目录；headless 模式要写别的目录，需设置 `CONCAT_MCP_ROOTS`（Windows 下用分号分隔路径）。

内置 50 个 MCP 工具，覆盖 `project_create` / `project_open` / `media_import` / `clip_add` / `clips_split` / `captions_add` / `title_add` / `effect_layer_add` / `export_start` / `export_wait` / `preview_frame` / `project_cover` 等，参数结构可用 `concat.exe --schema` 导出完整 JSON Schema。

## 七、下载与安装

官方渠道只有 concatapp.com 与 GitHub Releases，v0.2.15 提供 Windows setup.exe（110.3 MB）与 .msi（129.7 MB）、macOS dmg、Linux deb / rpm / AppImage / Arch 包、Android apk，以及 `SHA256SUMS` 校验文件。

Windows 首次打开可能弹 SmartScreen 提示，选「更多信息 → 仍要运行」；若安装后立刻退出，可从开始菜单打开「Concat (safe graphics)」。若 Smart App Control 拦截了未注册应用，则无法单独放行，需要在系统设置里调整该策略。

## 八、本机实测环境

- 系统：Windows 11 Pro 23H2（22631.6199）
- CPU：i7-13620H，16 线程；内存 63.74 GB
- 显卡：RTX 4060 Laptop 8 GB（驱动 580.88，实测全程未调用）
- 安装：`.msi` 管理解包到 `E:\AI\MyData\WorkBuddy\Concat`，程序目录 355 MB / 29 个文件；`LOCALAPPDATA`、`APPDATA` 与工作目录均重定向到 `E:\AI\MyData\WorkBuddy\ConcatWork`，未占 C 盘
- 素材：上一篇第 05 篇实测产出的中文火柴人样片 `preview.mp4`，19.93 秒、1280×720、30 fps、H.264 + AAC、1.30 MB

## 九、本机实测：20 秒中文样片，无头模式 3.13 秒导出

这次没点鼠标，走 `concat --mcp headless` 的 JSON-RPC 协议，依次调用 `concat_version` → `project_create`（1280×720 30fps）→ `media_import` → `clip_add` → `captions_add`（三条中文，含灰色底条）→ `preview_frame` → `project_save` → `export_start`（h264，crf 20）→ `export_wait`。

![本机实测导出的画面，灰色条为新加的中文字幕](https://raw.githubusercontent.com/zlinke-zhao/zlinke/main/docs/images/08-concat-test.jpg)

逐步耗时：

| 步骤 | 耗时 | 结果 |
|---|---|---|
| 建立项目 | 0.03 s | `concat-cn-demo`，1280×720 / 30fps，4 条默认轨道 |
| 导入素材 | 0.01 s | 媒体 ID `m6`，时长 19.933 s，含音频 |
| 加片段 | <0.01 s | 片段 `c7` 上轨 `t5` |
| 加三条中文字幕 | <0.01 s | 字幕轨 `t8`，中文渲染正常 |
| 预览帧 PNG | 0.53 s | 1280×720，345 KB |
| 保存项目 | 0.02 s | 写入 `concat.json` |
| 导出 598 帧 | 2.25 s | `state=done`，muxing 完成 |
| **合计** | **3.13 s** | 19.93 s / 1280×720 / 30fps / H.264 + AAC / 3.50 MB |

ffprobe 复核成品：Video h264 Main、yuv420p、bt709、1251 kb/s；Audio aac LC、48000 Hz、stereo、192 kb/s。

### 三个真实踩坑

1. **普通账号装 .msi 报 Error 1925**：msi 是全机器安装，需要管理员权限。改用 `msiexec /a concat.msi /qn TARGETDIR="E:\AI\MyData\WorkBuddy\Concat"` 做管理解包，即可把完整程序放到 E 盘并直接使用，不需提权；setup.exe 的 `/S` 参数在此版本不生效。
2. **不保存就退出，重开后素材丢失**：MCP 导入的素材只存在于当前会话内存。第一次测试没调 `project_save`，第二次打开项目再 `clip_add`，返回 `{"code":"refused","message":"The file m6 is no longer there."}`。把导入、上轨、字幕、保存放在同一会话内即可。
3. **叠加字幕压住原字幕**：给已有底部字幕的样片再加字幕，`captions_add` 默认 `offsetY=0.35` 正好盖住原字幕。调到 `0.20` 后两行分开，中文显示清晰。另外本次直接用 MCP 写入字幕文本验证渲染链路，**自动语音识别模型未下载，转写准确率不属于本次实测范围**。

## 十、适合谁，先别急的是谁

适合：做口播、教程、录屏、播客切片并想快速去口癖；不想付会员费或接受水印；希望素材与模型都在本地；想让 AI Agent 自动剪辑。

先等等：只用 iPhone / iPad 或 ARM 版 Windows；完全不想安装桌面软件；需要多人实时协作的团队剪辑流程。

## 十一、口径与免责

Star、版本、功能、系统要求与模型体积取自 Concat 官方 README、concatapp.com 的 system-requirements 与 install / MCP 指南，核对日期 2027 年 1 月 2 日；第九节为本机实测，其余为非本机实测。不同版本与不同素材下的性能表现会有差异，请以实际运行为准。

项目地址：https://github.com/jub0t/Concat
