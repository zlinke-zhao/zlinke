---
title: "alma 详细评测：把 Claude Code / Codex 变成聊天界面，手机上一键回答 Agent 提问"
date: "2027-01-01"
category: "评测"
tags: ["alma", "herdr", "AI Agent", "Claude Code", "Codex", "跨端协作", "开源工具", "AI工具评测"]
description: "Agent 跑到一半停下来问「要不要执行」，人不在电脑前就卡住。alma 把编码 Agent 的会话整理成聊天、把等待审批的排到最前，并让手机远程按钮回话与看桌面。这篇把 herdr 与 alma 的关系、全平台支持、自带 Agent 能力、配对方式与源码结构一次讲清。"
---

![alma 封面：Agent 在电脑里干活，手机上一键回话](https://raw.githubusercontent.com/zlinke-zhao/zlinke/main/docs/images/alma-cover.jpg)

让 AI 在电脑里跑一件长一点的活，最扫兴的时刻常常是它忽然停下来问一句：「这条命令要不要执行？」人离开座位，任务就悬在那里。

alma 做的是一件很具体的事：把电脑里跑着的 Agent 会话整理成对话界面，谁在等你拍板就排在最前面；离开电脑时，手机收到推送，点一下按钮就能继续。

先给三个基本判断：

- **它是什么**：一套跨 macOS / Windows / Linux / iPhone / Android 的 Agent 控制台，既是 `herdr` 的图形客户端，自身也是一套完整的 Agent harness。
- **要什么配置**：客户端本地不跑大模型，本地显存按 0 GB 算；模型与 API 侧要求取决于所选服务商，官方未给统一最低显存，标注待核实。
- **花多少钱**：客户端 MIT 开源免费；模型调用按你选的服务商计费。

功能与平台信息取自 [alma.now](https://alma.now) 官方页面、yetone/alma README 及 2027 年 1 月 1 日的 GitHub 公开数据，**属于整理与转述，不是本机实测**。

---

## 一、先分清 herdr 与 alma

这两个名字容易混，按职责拆开就清楚了：

| 名称 | 角色 |
|---|---|
| herdr | 让 Claude Code、Codex、pi 等编码 Agent 持续运行的底座（runtime） |
| alma | herdr 的图形客户端，把每个 Agent 窗格显示成干净的聊天；同时自带完整 Agent 能力，不依赖 herdr 也能用 |

![alma 桌面端会话与待审批提问官方截图](https://raw.githubusercontent.com/zlinke-zhao/zlinke/main/docs/images/alma-herdr-chat.jpg)

原本一屏滚动的终端记录，在这里变成可折叠步骤、格式化代码、一键展开子 Agent 的对话。想敲命令时随时切回真实终端，也可以从 `+` 菜单新建 Agent 与工作区，原有使用习惯不用改。

左侧按「Needs you / Working / Settled」分组。「Needs you」置顶并推到手机，是这套界面最有价值的设计：多个 Agent 并行时，不用挨个窗口找谁卡住了。

---

## 二、手机端能做什么

在电脑上安装 alma，手机通过 TestFlight（iPhone 公测）或 APK（Android）安装后扫配对码，即可连上电脑：

- **通知与回答**：Agent 停下来时手机推送；终端里的多选题变成按钮，选项变「Yes / No / 自定义」，也可直接批准命令、排队下一条消息、发送文件和照片。
- **远程屏幕**：实时查看电脑桌面并操作，支持点按=单击、长按=右键、拖动=滚动、双指缩放，带完整键盘与听写/剪贴板互通；横屏可铺满手机。
- **多机汇总**：所有配对电脑的 Agent 汇到一个「Agents home」列表，标注来源机器，回复路由回对应设备。
- **实时旁看 Agent 浏览器**，支持画中画；**Today** 信息流汇总各 Agent 与例行任务的产出。

![alma 手机端把 Agent 提问变成按钮的官方截图](https://raw.githubusercontent.com/zlinke-zhao/zlinke/main/docs/images/alma-mobile-ask.jpg)

手机与电脑之间可走 alma 的端到端加密中继，也可以在同一 Wi-Fi 下直连。

![alma 桌面端、手机端与远程屏幕协同示意图](https://raw.githubusercontent.com/zlinke-zhao/zlinke/main/docs/images/alma-devices-chart.jpg)

---

## 三、和托管平台、纯终端对比

| 对比项 | 托管 Agent 平台 | 纯终端 | alma |
|---|---|---|---|
| 会话存放 | 多在云端 | 本机 | 本机数据库（local-first） |
| 离开电脑 | 网页续接 | 需另配远程登录 | 手机推送 + 按钮回话 + 远程桌面 |
| 模型选择 | 平台指定 | 看命令行配置 | OpenAI、Anthropic、Gemini、DeepSeek、OpenRouter 及兼容端点，会话中途可换 |
| 原终端习惯 | 需迁移 | 原生 | 保留，随时切回 |
| 加密连接 | 由平台决定 | 自配 SSH 等 | 端到端加密 relay 或同 Wi-Fi 直连 |

### 自带 Agent 能力

alma 本身也是完整 harness：Skills、MCP、内置可观看的浏览器、Artifacts（回答变成实时文档、图表、小应用）、网络搜索，以及一份可读可编辑的长期记忆。会话存在自己机器的数据库里，API 密钥直连模型服务商。

### herdr 下可读取的 Agent

官方列出的包括 Claude Code、Codex、pi、omp、Antigravity（agy）、OpenCode、Grok Build、CodeBuddy Code、Dim：实时终端之外，前几类提供完整对话记录，多数提问会转成按钮。

---

## 四、平台、安装与配对

| 平台 | 状态 | 获取方式 |
|---|---|---|
| macOS | 稳定（Apple Silicon 与 Intel） | [alma.now](https://alma.now/#download) 安装包 |
| Windows | 稳定 | 同上 |
| Linux | 稳定 | 同上 |
| iPhone / iPad | 公开测试 | TestFlight |
| Android | 公开测试 | GitHub `yetone/alma-releases` 提供 APK |

普通用户不需要编译：装好桌面端后，alma 会自动发现本机 herdr 服务；手机端扫码配对即可。若要从源码构建，要求 Go（版本见 `desktop-native/go.mod`）、Node.js 22+、pnpm 10：

```sh
pnpm install
pnpm build:server              # 生成 bin/server.mjs
cd desktop-native && go run .  # 启动桌面端，alma-server 运行在 23001+
```

移动端分别用 `xcodegen generate` + Xcode、`./gradlew :app:assembleDebug` 构建；测试命令见 README 的 Tests 一节。

---

## 五、仓库结构（供想读源码的读者）

| 目录 | 内容 |
|---|---|
| `desktop-native/` | Go + Mygo 桌面原生应用（macOS / Windows / Linux） |
| `electron/` | `alma-server`：REST + WebSocket、SQLite（Drizzle）、AI SDK providers、频道、relay 与推送 |
| `server-go/` | `alma-server` 的 Go 迁移版，接管端口并在必要时拉起 Node 子进程 |
| `ios-native/` | Swift 6 + SwiftUI 客户端 |
| `android-native/` | Kotlin + Jetpack Compose 客户端 |
| `relay-server/` | 手机与桌面端到端加密中继的部署 |
| `shared/` | 前后端共享契约：本地化、thread ledger 规范、relay E2E、API 类型、主题 |
| `website/` | alma.now 与其文档 |
| `postmortem/` | 事故复盘记录 |

---

## 六、常见问题

**Q：alma 与 herdr 是什么关系？**
herdr 是底层运行时，alma 是图形界面；alma 不依赖 herdr 也能作为独立 Agent 使用。

**Q：用了 alma 要改变 herdr 的用法吗？**
不用。继续按原来的方式在 herdr 里启动 Agent，alma 会自动找到本机服务，也可以直接新建 Agent 与工作区。

**Q：模型侧要什么显卡？**
客户端本地 0 GB；模型由所选服务商或本地部署决定，官方 README 未给统一最低显存，标注待核实。接云端 API 时按服务商计费，想全离线需自行配置本地模型。

**Q：手机端稳定吗？**
目前是公开测试阶段，iOS 走 TestFlight、Android 提供 APK；对稳定性要求很高的场景，先以桌面端为主。

**Q：数据存在哪里？**
会话在用户本机数据库，API 密钥直连服务商；手机与桌面之间走端到端加密中继或同 Wi-Fi 直连。

---

## 写在最后

项目 2026 年 12 月 24 日开仓，截至 2027 年 1 月 1 日为 8,556 Star、1,391 Fork，MIT 协议，当天仍有提交。

本文为个人整理的使用观察，不代表任何公司立场。内容取自官方公开页面与 GitHub 数据（核对日期 2027-01-01），非本机实测；接入何种模型、是否开启手机配对，建议按自己的安全要求决定。
