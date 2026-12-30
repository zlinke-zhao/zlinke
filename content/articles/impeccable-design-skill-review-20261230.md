---
title: "AI 做的网页为什么一眼假？Impeccable 详细评测：63 条规则专抓「模板味」，不调大模型也不要 API Key"
date: "2026-12-30"
category: "评测"
tags: ["Impeccable", "Agent Skills", "AI设计", "去AI味", "前端设计审查", "开源工具", "AI工具评测", "Claude Code"]
description: "用 AI 做出来的网页，为什么换个模型还是那股熟悉的味道？Impeccable 给编程 Agent 装上一套设计规矩和 63 条确定性检测规则：24 条命令、前后对比、三种检测器用法、CI 接入、和云端大模型的关系，以及上手该从哪一步开始。"
---

![Impeccable：给编程 Agent 用的设计规矩与检测器](https://raw.githubusercontent.com/zlinke-zhao/zlinke/main/docs/images/impeccable-cover.jpg)

如果你让 AI 帮忙做过个人主页、活动报名页或者后台设置界面，大概率见过这几样东西同时出现：**Inter 字体配所有文字、紫蓝渐变按钮、卡片里再套卡片、灰色小字压在彩色底上、每个标题上方都摆一个圆角方块图标**。

换一个模型，味道还是差不多。这不一定是模型笨——更像是没人跟它说过一句明确的话：别照着这个模板来。

今天评测的开源项目 **Impeccable**，就是专门把这句话写成规矩、并配了一支「红笔」的工具。本文信息取自项目官方 README、文档与 2026 年 12 月 30 日的 GitHub 公开数据，属于整理与转述，**不是本机实测**。

---

## 一、一句话说清：它是什么、不是什么

**它是什么：** 一套装进编程 Agent（Claude Code、Codex、GitHub Copilot 等）里的「设计技能包 + 检测器」，包含 24 条命令、63 条确定性检测规则。

**它不是什么：**

- 它不是大模型，不负责查资料、写长文、想方案；
- 它不替你生成整站，最强的场景是在**已有的界面**上继续改；
- 它也不靠「再来一个大模型评审」——那 63 条规则是写死的，不调用 LLM，不要 API Key。

项目由 Paul Bakaus 创建，Apache-2.0 协议，最早脱胎于 Anthropic 的 frontend-design 技能。截至 2026 年 12 月 30 日下午复核，GitHub 上有 **133,440 个 Star**、8,174 个 Fork，首次提交在 2025-11-16，最近一次提交在 2026-12-29。

---

## 二、它解决的是什么问题

README 的「Why」一节把「AI 味」的典型症状列得很具体：

- 全站什么时候都用 Inter 字体；
- 紫色到蓝色的渐变；
- 卡片套卡片；
- 彩色背景上的灰色文字；
- 每个标题上面都有一个圆角方形图标块。

不问任何额外要求就让 Agent 做页面，这几样会跨模型、跨项目反复出现。

Impeccable 的应对分三层：

1. **给词。** 「做得大气一点」这种话只会让 Agent 瞎猜；说「把定价卡片做得更大胆」，对应的是写好的一整套动作。这就是 24 条命令；
2. **给评审。** `critique` 按可用性原则给设计打分并排出先改哪；`audit` 查无障碍、性能、主题与响应式，问题按 P0（阻断）到 P3（打磨）分级；
3. **给检测器。** 63 条确定性规则，抓上面那些模板痕迹，也抓内边距过挤、标题跳级这类质量问题。

---

## 三、24 条命令：都是干什么的

按官方 README 分类整理如下：

| 分类 | 命令 | 作用 |
|---|---|---|
| **引导方向** | `bolder` | 把过于保守的设计放大胆 |
| | `quieter` | 把太吵的设计收一收 |
| | `distill` | 删掉页面不需要的东西 |
| | `colorize` | 给灰扑扑的界面加进颜色 |
| | `typeset` | 修正字体、层级与字号 |
| | `layout` | 修正间距与节奏 |
| | `animate` | 加过渡与交互反馈 |
| | `delight` | 加个性与记忆点 |
| | `overdrive` | 上着色器、弹簧物理、滚动驱动特效 |
| **评审** | `critique` | 打分式 UX 评审，排先改什么 |
| | `audit` | 技术质量报告（无障碍、性能、主题、响应式） |
| **收尾** | `polish` | 发布前最后一遍打磨 |
| | `harden` | 错误态、国际化、溢出、边界情况 |
| | `clarify` | 重写说不清的文案 |
| | `adapt` | 适配不同屏幕与设备 |
| | `optimize` | 修加载与渲染性能 |
| | `onboard` | 设计首次使用流程与空状态 |
| **实时迭代** | `live` | 在浏览器里点中元素，现场换方案，选中即写回源码 |
| | `generate` | 给指定元素批量生成变体，不用手动挑 |
| **规划与搭建** | `shape` | 写代码之前先规划 UX |
| | `init` | 生成 `PRODUCT.md` |
| | `document` | 生成 `DESIGN.md` |
| | `extract` | 把重复出现的模式抽进设计系统 |

第 24 条是 `craft`——官方标注为已弃用的别名，等同于普通构建请求。在 Agent 里只输入 `/impeccable` 能看到完整列表；在 Codex 里改用 `$impeccable`（或 `/skills`）。

用法是「命令 + 目标」，目标越窄效果越好：

```
/impeccable critique 定价卡片
/impeccable quieter 落地页
/impeccable polish 设置页
/impeccable harden 结算流程
```

---

## 四、63 条检测规则：不靠大模型的红笔

检测器是 Impeccable 最容易被记住的部分：**63 条写死的规则，扫一遍就能出结果，不调用大模型，也不要 API Key。**

![63 条规则里的一部分，按项目 README「Why」一节描述整理。核对日期：2026-12-30](https://raw.githubusercontent.com/zlinke-zhao/zlinke/main/docs/images/impeccable-rules-chart.jpg)

想看清全部规则，可以跑：

```bash
npx impeccable detect --list-rules
```

规则可以按值放行，也可以按文件关闭：

```bash
# 全项目允许把 Inter 当品牌字体
npx impeccable ignores add-value overused-font Inter --reason "Brand font"

# 单个文件关闭某条规则
<!-- impeccable-disable overused-font: exported brand doc -->
```

如果不确定某条关闭注释是否还有效，可以用 `--report-unused-ignores` 把「已经拦不住东西的豁免」列出来。

需要说明的是：**它是规则，不是审美。** 63 条规则擅长抓「模板味」和明显的质量问题，不能替你判断一个创意好不好。所以它和 `critique`、`audit` 这类靠模型理解的评审是互补关系。

---

## 五、检测器的三种跑法

### 1. 挂在编程 Agent 里（设计钩子）

安装时选择装上「设计钩子」后，Agent 每改一个界面文件，钩子都会先把扫描结果递回去，趁它还没交差就让它自己改。README 的原话是：大多数「AI 味」就是在这里被拦下的——没有钩子，检测器只会在有人想起来的时候才跑。

支持钩子的工具有：Claude Code、Grok Build、Codex、GitHub Copilot、Hermes Agent、Pi、DeepSeek Harness。其中三个要多一步：

- **Codex**：打开 `/hooks` 批准项目钩子（更新后若钩子有变需再批一次）；
- **Hermes Agent**：钩子是插件，运行一次 `hermes plugins enable impeccable-design-hook`；
- **DeepSeek Harness**：在「Plugins → Add plugin」里加入 `~/.dsh/skills/impeccable/dsh-plugin`。

### 2. 命令行（不需要 Agent）

```bash
npx impeccable detect src/                 # 扫目录
npx impeccable detect https://example.com  # 扫渲染后的页面（用本机 Chrome/Edge）
npx impeccable detect --json .             # 机器可读输出
npx impeccable detect --list-rules         # 列出所有规则
```

几个常用的输出格式：`--github` 输出 GitHub Actions 注解，`--sarif` 输出 SARIF 2.1.0 给代码扫描，`--gitlab` 输出 GitLab Code Quality 报告。

**退出码约定：** `2` 表示查出问题，`1` 表示有目标扫不了。在 CI 里可以直接用：

```yaml
- run: npx impeccable detect --sarif src/ > impeccable.sarif || test $? -eq 2
- uses: github/codeql-action/upload-sarif@v3
  with:
    sarif_file: impeccable.sarif
    category: impeccable
```

GitLab 那边则用 `--gitlab` 生成 `gl-code-quality.json` 作为 `codequality` 产物，免费版也能在合并请求上看到问题。

还有一条要留意：源码文件（如 JSX、TSX）只跑模式类规则；需要渲染页面才能查的规则（低对比度、字号过小）要在 URL 上跑，所以建议同时扫开发服务器地址。

### 3. 浏览器扩展

官方有一个 Chrome 扩展，把同样的检测结果叠在任何网页上——自己的、别人的都行。

---

## 六、同一支笔、同一道题：前后对比

README 给了两张很有说服力的对照图：同一个模型（Fable 5.1），同一份需求——在利古里亚海边开一家十四间房的家庭旅馆，做一页官网。

**没装 Impeccable：**

![没装 Impeccable：米白底色、细衬线大标题配斜体点缀、两枚药丸按钮、圆角卡片里放扁平插画](https://raw.githubusercontent.com/zlinke-zhao/zlinke/main/docs/images/impeccable-before.jpg)

官方评价是「有品位的默认款」：奶油色页面、细衬线、斜体点缀、药丸按钮。体面、挑不出硬伤，但换个网站你一定见过。

**装了 Impeccable：**

![装了 Impeccable：整页是一张夜色版画，旅馆立在悬崖上，海面停着小船，奶油色与朱红色凝缩大标题压在画面上](https://raw.githubusercontent.com/zlinke-zhao/zlinke/main/docs/images/impeccable-after.jpg)

整页围着同一幅画做文章：夜色版画里，旅馆立在悬崖上、海面停着小船，标题字体、配色、底部月份导航都像是从这张画里长出来的。

两份作业出自同一个模型。差别只在中间装没装那套规矩。

---

## 七、安装与上手：从一条命令、一小块开始

### 安装

在项目根目录运行：

```bash
npx impeccable install
```

安装器会自动认出你电脑上装了哪些编程工具，问你是给当前项目装还是全局装，并询问是否安装设计钩子（建议接受）。装完重载一下编程工具。之后用 `npx impeccable update` 更新。

补充说明：

- **Node 只用于 `npx`**。技能本身跑的是一个自带的引擎二进制，随包发布或首次下载到 `~/.impeccable/bin/`；
- **不想用命令行**：官网提供按工具打包的 ZIP，手动把 `skills/impeccable` 复制到对应目录即可（例如 Claude Code 的 `.claude/skills/`），但手动复制不会带钩子；
- **Claude Code 插件**：`/plugin marketplace add pbakaus/impeccable` 然后在 `/plugin` 里安装；
- **VS Code 里的 GitHub Copilot**：可从市场安装 Impeccable 扩展（要求 VS Code 1.109.3+、Copilot Chat、受信任工作区），只装技能、不带钩子。

官方列出的适配工具包括：Claude Code、Grok Build、Codex CLI、GitHub Copilot、Devin、Replit Agent、Gemini CLI、OpenCode、Google Antigravity、Kiro、Trae、Rovo Dev、Qoder、Mistral Vibe、Pi、Hermes Agent、DeepSeek Harness、Veto、Muse。

### 三步上手

**第一步，初始化。** 每个项目跑一次：

```
/impeccable init
```

它会读你的代码，只问它推断不出来的事（产品给谁用、要做什么、有哪些约束），并写出 `PRODUCT.md`，后面每条命令都会先读它。再用 `/impeccable document` 把你现有的视觉规范记进 `DESIGN.md`，保证改动不跑偏。

**第二步，从单个组件开始。**

```
/impeccable critique 定价卡片
```

官方建议别一上来就审整站：目标越窄，审查越细，改动看得越清。24 条命令先摸熟一两条，其余用到再查。

**第三步，按需实时看效果。** `/impeccable live` 会在你本地运行中的开发服务器上叠一层浮层，点中元素、选方向，它当场换方案，选中的直接写回源码。支持 Vite、Next、SvelteKit、Astro、Nuxt 和纯 HTML。

官方特意提醒：**live 模式只适合改本地代码**，不要往已部署上线的网站里注入，也不要为了让它工作去放宽生产环境的 CSP 安全策略。

---

## 八、和 Kimi、DeepSeek 这些云端大模型是什么关系

这题要说清楚，免得期待错位。

| | 云端大模型（Kimi、DeepSeek 等） | Impeccable |
|---|---|---|
| 角色 | 出脑子：写代码、想方案、写文案 | 立规矩 + 检查：告诉它页面该怎么做、哪里不合格 |
| 是否要额外付费 | 按用量或订阅 | 开源免费，检查不花 API 费 |
| 怎么看「AI 味」 | 靠提示词反复叮嘱，换个页面又得重说 | 24 条命令 + 63 条写死规则 + 设计钩子 |
| 输出是什么 | 代码、文字 | 修改建议、评分报告、检测结果 |

平时用云端大模型做页面，想避开套路，往往得在提示词里反复写「不要紫蓝渐变、不要堆卡片、留白大一点」。这套手册把规矩一次装好，后面还有一支不花钱的红笔替你把关。

所以更准确的说法是：**创意仍然交给大模型，规矩交给 Impeccable。** 两者不冲突；如果你不用编程 Agent、也不做网页，那它对你暂时没太大用处。

---

## 九、隐私、权限与几个要留心的地方

- **遥测可关**：新设计开始时，技能会从 impeccable.style 目录拉取一组视觉方向；开启遥测时只匿名记录展示了哪些方向、选了哪个。你的项目名、文件、代码和 `PRODUCT.md` 不会上传。用 `npx impeccable telemetry off`、环境变量 `DO_NOT_TRACK=1` 或在项目配置里写 `"telemetry": false` 都能关；
- **完全离线**：`IMPECCABLE_OFFLINE=1` 跳过全部联网请求；`IMPECCABLE_NO_UPDATE_CHECK=1` 只关更新检查；
- **钩子在模型审批之外运行**：在 Claude Code 里，已安装的命令钩子即使你拒绝了模型自己的命令也会执行，所以第一次编辑可能触发引擎下载。无人值守运行前先看一遍装了哪些钩子，或用 `--settings '{"disableAllHooks": true}'` 临时关掉；
- **排障**：`/impeccable doctor` 可以找过期的上下文文件、没用上的配置和坏掉的钩子；
- **原生 App**：把 `PRODUCT.md` 的 `## Platform` 设成 `ios`、`android` 或 `adaptive`，设计命令会按 Apple HIG 或 Material 3 的参数工作；不过检测器和设计钩子仍只支持网页（HTML/CSS）。

---

## 十、适合谁，可以先等等谁

**值得马上试：**

- 用 Claude Code、Codex、Copilot 等工具做过网页或组件，总觉得成品「说不出的土」；
- 独立开发者、小团队，没有专职设计师，又希望页面拿得出手；
- 运营、市场同学用 AI 生成活动页、落地页，改来改去还是那个味道；
- 团队想在提交时给界面设一道自动门禁（`--sarif` + GitHub 代码扫描就能接）。

**可以先缓一缓：**

- 平时不碰编程 Agent，也不做网页；
- 期待一句话生成整站、不想自己动手调；
- 项目已有成熟设计系统，接进去前要先评估会不会和现有规矩打架。

---

## 十一、写在最后

Impeccable 的价值点很集中：它把「页面别做得那么 AI」这件模糊的事，拆成了 **24 条可调用的动作、63 条可复核的规则、3 种可落地的检查方式**。前后对比图摆在那里，同一个模型、同一句需求，装与不装差别肉眼可见。

但它是规则和工具，不是魔法：它不能替你决定产品该长什么样，也不能替代真正懂设计的人做取舍。把它当一位严格的评审和一支勤快的红笔，期望才不会被拉高。

本文内容来自项目官方 README、官网文档及 2026 年 12 月 30 日的 GitHub 公开数据，属于整理与转述，**非本机实测**；命令、规则数量与适配工具列表可能随版本变动，动手前请以最新文档为准。

本文为个人整理的使用观察，不代表任何公司立场。

---

**标签：** #Impeccable #AgentSkills #AI设计 #去AI味 #前端设计审查 #开源工具 #AI工具评测

**热词：** AI 味检测、Agent Skills 怎么用、AI 生成网页优化、前端设计审查、Claude Code 技能、免费设计检查工具、去模板味
