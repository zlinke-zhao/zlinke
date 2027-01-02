---
title: "agent-sprite-forge 详细评测：把 2D 游戏美术规范装进 Agent，一句话出整套动作帧"
date: "2027-01-02"
updated: "2027-01-02"
category: "评测"
tags: ["agent-sprite-forge", "Agent Skill", "AI游戏素材", "像素画", "Godot", "Unity", "开源工具", "AI工具评测"]
description: "MIT 开源的 2D 美术技能包：先定一张大师图，再派生待机、走、跑、攻击、受伤整套精灵帧，导出 Aseprite、Godot 4、Unity 与 Tiled。附四种 AI 组合的官方单次耗时、安装命令、提示词模板与已知限制，Star 16,958（2027-01-02）。"
---

![agent-sprite-forge 封面：一句话生成游戏素材，像素角色和动作帧一次出](https://raw.githubusercontent.com/zlinke-zhao/zlinke/main/docs/images/cover-07-sprite.jpg)

这是「把 AI 装进自己电脑」系列第 7 篇的详细版。公众号只讲了主线，这里把能力清单、官方四组 AI 对比、安装命令、提示词模板和已知限制都收齐。

## 一、三个基本判断

- **能做什么**：一批给 AI Agent 看的 2D 美术规程（Skill），用来生成像素角色、精灵图与动作帧、八方向小人、可旋转会破碎的道具、带风水电的活地图，以及整套可玩 HTML 页面；可导出到 Godot 4、Unity、Aseprite、Tiled 与 LDtk。
- **要什么配置**：Skill 本身 0 GB 独立显存；需要有已登录的 Codex / Grok / Antigravity CLI，或自备 API Key 的 Agent 宿主；Python 依赖 `numpy>=1.26`、`Pillow>=10.1`、`scipy>=1.11`；视频片段需 FFmpeg 5.1+，HD-2D 战斗与横版滚动需 Blender 4.2+。
- **花多少钱**：MIT 开源，Skill 免费；实际画图、出视频走你已有的 AI 订阅或 API，按各自计费。

版本口径：v1.2.2（2026-12-31 发布），Star 16,958，仓库创建于 2026-04-23，核对日期 2027-01-02（GitHub API）。**以下功能与耗时均为官方 README 资料整理，非本机实测。**

## 二、它解决的具体问题

AI 画图单张常常不错，凑成一套却容易走样：帽子歪了、脚滑了、调色板漂了。agent-sprite-forge 把流程拆成四步：

1. 你说要什么，Agent 先补齐尺寸、视角、动作等缺项并做规划；
2. AI 按你已登录的服务画出第一张，你点头认可后才往下派生；
3. 技能包里的工具量背景、对像素网格、统一尺寸与调色板、核对时序与脚底位置，**只重画坏掉的那一张**；
4. 交付引擎能直接读的文件：带时序的 PNG 帧与精灵图、Aseprite、Godot 4、Unity、WebM / MP4、Tiled / LDtk 地图，可玩页面是单个 HTML 文件。

## 三、完整能力清单

| 类别 | 能产出什么 |
|---|---|
| 动作帧 | 从一句话设计关键帧，无需视频片段和骨骼；先确认一张静帧，再派生 idle / walk / run / attack / hurt / jump 整套 |
| 道具与物体 | 一张图转 32 个朝向，会受光、会碎成零件 |
| 方向 | 俯视角八方向站立与行走小人 |
| 地图 | 带风、水、灯光的可行走活地图；HD-2D Boss 战、有纵深的横版关卡；可玩页面单 HTML |
| 像素与风格 | 真 1x 像素统一网格；也可按你给的一张参考图出高清手绘风 |
| 导出目标 | Godot 4、Unity（含一键切图与建动画片段的导入脚本，官方在 Unity 6000.4.4f1 试过）、Aseprite、WebM / MP4、Tiled、LDtk |

## 四、官方效果图

![四种 AI 组合画出的同一记飞踢](https://raw.githubusercontent.com/zlinke-zhao/zlinke/main/docs/images/07-fighters.jpg)

![同一句要求画出的两只水獭伐木工](https://raw.githubusercontent.com/zlinke-zhao/zlinke/main/docs/images/07-otters.jpg)

## 五、一份订阅够不够：官方四组耗时对照

README 里「One AI subscription is enough」一节，用同一句「飞踢」要求跑了四组配置，并附耗时。这是官方**单次实测、非排名、非本机实测**，用来看组合差异。

| 你已有的组合 | 谁导演、谁画 | 这一记飞踢加一次跑动用了 |
|---|---|---|
| Codex 单独 | 自己导演并画 | 6 张图，13 分钟 |
| Grok 单独 | 导演，视频模型负责动起来 | 3 个片段，22 分钟 |
| Claude Code + Codex | Claude 导演，Codex 画 | 12 张图，101 分钟 |
| Claude Code + Codex + Grok（官方推荐组合） | Grok 片段示范动作，Codex 逐帧画，Claude 导演与检查 | 13 张图 + 2 个片段，65 分钟 |
| Antigravity | 自己导演并画 | 2 张图，23 分钟，随后图片额度用完 |

另一组「穿格子衫拿斧头的胖水獭伐木工」：Codex 用 5 张图 13 分钟，Grok 用 6 张图加 1 个片段 30 分钟。

结论很朴素：**一份订阅就能出活**，叠三套换来更细的动作参考，但耗时和花费跟着涨。建议先用手头已有的那一份跑一个动作试试。

## 六、安装命令

最快路径（四个 Agent 一次装齐，需要 Node.js）：

```bash
npx skills add 0x0funky/agent-sprite-forge -g --skill "*" -a claude-code codex
python -m pip install "numpy>=1.26" "Pillow>=10.1" "scipy>=1.11"
```

Grok 与 Antigravity 读取和 Codex 相同的 `~/.agents/skills` 目录。

只装 Claude Code 插件：

```bash
claude plugin marketplace add 0x0funky/agent-sprite-forge --sparse .claude-plugin skills
claude plugin install agent-sprite-forge@agent-sprite-forge
python -m pip install "numpy>=1.26" "Pillow>=10.1" "scipy>=1.11"
```

只装 Codex 插件：

```bash
codex plugin marketplace add 0x0funky/agent-sprite-forge --sparse .agents/plugins --sparse skills
codex plugin add agent-sprite-forge@agent-sprite-forge
python -m pip install "numpy>=1.26" "Pillow>=10.1" "scipy>=1.11"
```

没有 Node.js 或只想给单个项目用，官方另有手动安装说明。可选依赖：片段需要 FFmpeg 5.1 或更新，HD-2D 战斗与横版需要 Blender 4.2 或更新。

## 七、可以直接改的提示词模板

先出三版静帧，再派生整套动作并导出给 Godot：

```text
Use $generate2dsprite to make a master still of [谁] for a 2D [游戏类型], side view,
facing right. Show me three takes. Then use $video2dsprite to turn the one I approve
into idle, run, attack and hurt, and export it for Godot.
```

不拍视频，直接让图像模型设计关键帧：

```text
Use $generate2dsprite on my finished sprite hero.png and let the image model design an
attack from key drawings, no video clip: [动作，从起手到回到站姿，以及两只手各自做什么].
Show me the six key drawings before you go on.
```

做可走动的活地图：

```text
Use $generate2dmap to make a living map from above that I can walk through in the browser:
[地点]，[时间]，由 [两三种材质] 构成。那里能找到 [三样东西]。
```

README 还给了「会转会碎的道具」和「HD-2D Boss 战」的模板，以及官方推荐的三套组合调用写法。

## 八、已知限制与边界

- 官方明说：**手和脸要自己看**，工具判断不了画得对不对。
- 可玩页面是网页，不是引擎工程；官方只在一台 Windows 电脑的 Chrome 与 Edge 上验证过。
- 「API keys are optional」的含义是可用已登录的 Codex / Grok / Antigravity CLI，并非零账号零订阅。
- 更细的未验证项见仓库 `docs/known-limitations.md`。

## 九、和按张收费的绘图网站怎么选

只想要一两张封面或插图，网页绘图工具更省事；要把一个角色做成待机、走、跑、攻击、受击一整套、还要对齐像素网格并进 Godot 或 Unity，这类技能包省的是反复返工的时间。

## 十、适合谁，先别急的是谁

适合：独立 2D 游戏作者；已经在用 Claude Code / Codex 等终端 Agent；需要统一风格的整套角色、图标与动图素材。

先等等：只画单张图；还没接触过终端 Agent 和 AI 订阅；想要一键出成片的视频工具（那属于另一类软件）。

## 十一、口径与免责

Star 数、版本、安装命令、官方效果图与耗时数据均取自 agent-sprite-forge 官方 README 与发布页，核对日期 2027 年 1 月 2 日，**非本机实测**。出图质量、耗时与订阅花费取决于所选 AI 服务与提示词，请以实际运行为准。

项目地址：https://github.com/0x0funky/agent-sprite-forge
