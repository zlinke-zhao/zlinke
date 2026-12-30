---
title: "8GB 显卡能跑多大的大模型？LocalMaxxer 详细评测：Qwen 4 跑到 100 tok/s，DeepSeek V4.1 Flash 也能上"
date: "2026-12-30"
category: "评测"
tags: ["LocalMaxxer", "本地部署", "本地大模型", "8GB显存", "Qwen 4", "DeepSeek V4.1 Flash", "开源工具", "AI工具评测", "离线AI"]
description: "8GB 显卡的电脑到底能不能自己跑大模型？能跑多大的、速度多快、装起来难不难、和网页版 Kimi / DeepSeek 差在哪？这篇把 LocalMaxxer 的硬件门槛、官方速度表、安装步骤、隐私机制和已知限制一次讲清，所有数字标明来源与核对日期。"
---

![LocalMaxxer 官方主视觉：Qwen 4 在 8GB 显卡上以约 100 tok/s 写代码](https://raw.githubusercontent.com/zlinke-zhao/zlinke/main/docs/images/localmaxxer-cover.jpg)

先用三句话把结论摆在前面：

- **能跑。** LocalMaxxer 官方数据：Qwen 4 35B-A3B 在 RTX 4060、RTX 3060、RX 6600、RX 7600 这类 8GB 显卡上，聊天 100–120 tok/s，Agent 模式 70–85 tok/s。
- **还能跑更大的。** DeepSeek V4.1 Flash（7000 多亿参数的模型）在「8GB 显卡 + 16GB 内存 + NVMe 硬盘」的电脑上，开 Turbo 峰值 30 tok/s，日常 15–20 tok/s。
- **免费、离线。** 开源项目（MIT 协议），没有账号、没有订阅；模型下载完，断网也能用。

这是一款什么样的软件、这些数字是怎么来的、8GB 这一档值不值得试，下面一项一项说清楚。文中所有速度、显存、内存数据均来自项目官方 README 与 GitHub 公开信息，核对日期为 2026 年 12 月 30 日，**属于整理与转述，不是本机实测**。

---

## 一、LocalMaxxer 是什么

LocalMaxxer 是一个装在自己电脑上的本地 AI 桌面应用：聊天、写代码、跑 Agent、生成图片、做小视频、定时任务，都在一个软件里完成。

几个关键事实：

| 项目 | 情况 |
|---|---|
| 开源协议 | MIT |
| 仓库 | github.com/LocalMaxxer/LocalMaxxer |
| 官网 | localmaxxer.org |
| 建仓时间 | 2026-12-15（很新的项目） |
| 支持系统 | Windows 10/11、Linux、macOS 13+（仅 Apple Silicon） |
| 推理引擎 | 从零用 Rust + Vulkan 编写，不需要 CUDA、ROCm、Python |
| 收费 | 免费开源，无账号、无订阅、无使用次数限制 |
| Star 数 | 1,174（截至 2026-12-30 下午复核） |

它和 Ollama、LM Studio 这类通用本地模型工具的区别，官方在 README 里说得很直接：Ollama、LM Studio 是通用型应用，什么模型、什么硬件都能跑；LocalMaxxer 只干一件事——**在大多数人真正拥有的 8GB 显卡上，把大型混合专家（MoE）模型跑到尽可能快**。

![LocalMaxxer 官方 README 主视觉：启动后 Qwen 4 在 8GB 显卡上写代码，官方标注约 100 tok/s](https://raw.githubusercontent.com/zlinke-zhao/zlinke/main/docs/images/localmaxxer-hero.jpg)

---

## 二、它到底能做什么

不少人以为本地模型就是「一个能聊天的对话框」。LocalMaxxer 把功能铺得比较开，下面按类别列全。

### 1. 聊天与写作

| 功能 | 说明 |
|---|---|
| 实时速度显示 | 每条回复都显示 tok/s、首字延迟和上下文占用环 |
| 上下文长度 | 4K 到 1M tokens，取决于内存；8GB 显卡上 Qwen 4 在 256K 时仍能保持速度 |
| 思考档位 | 关闭 / 低 / 高 / 超高，可自设上限 |
| 代码高亮 | C、C++、C#、Java、JavaScript、TypeScript、Rust、Go、Kotlin、Swift、PHP、Python、SQL、HTML、CSS 等 |
| 消息操作 | 任意一条消息都能复制、编辑、重试 |
| 附件 | PDF、Word、Excel、PowerPoint、OpenDocument 以及各类文本、代码文件 |
| 搜索 | Ctrl+K（Mac 为 ⌘K）搜索所有聊天和命令 |

### 2. Agent 工具（Tools）

打开 Tools 之后，它就不只是聊天了，会在你指定的文件夹里自己干活：

- **文件**：读取、写入、编辑、列目录、搜索；
- **终端**：运行命令，包括后台长任务，并读取输出；
- **浏览器**：打开网页、点击、读取页面；
- **联网搜索**：DuckDuckGo、Bing 或 Brave，带来源，分 Quick / Balanced / Deep 三档；
- **预览**：它写出来的网页、游戏、3D 场景，直接在聊天旁边打开；
- **权限**：可以设成每个动作先问你，也可以设成 Bypass 让它自己干。

### 3. PC Maxxer：让模型直接操作你的电脑

这是项目里比较特别的一个功能，官方说灵感来自 ChatGPT 的电脑操作能力，但放到了本地：

- **文字模式**：在任意对话里打开开关，输入任务，它会打开应用、点击、输入、填表；
- **语音模式**：点顶栏的按钮直接说话，它用屏幕上的短字幕回复；语音会话不保存。

原理上，引擎读取你当前窗口的按钮、输入框和文本，组成一个列表交给 Qwen 4，模型决定下一步，引擎去点或输入，然后再读一遍窗口。**不截屏，不往磁盘写入任何东西**。安全方面：随时按 Esc 停止；凡是删除、发送、发布、购买、安装或打开命令行窗口，都会先问你；并且从不输入密码。

### 4. 图像与视频

- **图像**：Image 标签页里用 Qwen-Image-2.1 Turbo 在显卡上出图（4-bit 9.9GB 适合 8GB 显卡；8-bit 13.3GB 适合 12GB 显卡）。不满意可以接着说「背景也改成卡通风格」，Small tweak 保留原图微调，New take 重新生成。
- **视频**：Video 标签页里，Qwen 4 把你要的视频**写成一段程序**，再由 LocalMaxxer 逐帧渲染成 MP4。支持 1920×1080、竖屏 1080×1920、方形 1080×1080，最长 5 分钟，带配音、配乐和音效；支持人物姿势、表情、口型、服装，支持推拉镜头、视差、慢动作、转场，还能自动检查文字出框、文字遮脸、人物切头并修正。官方特意对比了一句：大多数 AI 视频工具要 24GB 到 80GB 的显卡，给的是不好改的成片，而这里是「写代码再拍出来」。

### 5. 其他

- **Skills 技能**：文本文件（`.md`）教模型怎么做事，可导入 ClawHub 或 Anthropic 的 skills 合集，也可自己写；所有模型都能用。
- **Jobs 定时任务**：给一个提示词和一个时间表，到点自己干——整理下载文件夹、写更新日志、把新的 CSV 转成带图表的 HTML 报告等等。
- **语音输入**：内置离线 Whisper，可选 Base（148MB）、Small（488MB）、Large v3 Turbo（574MB）。
- **下载与更新**：模型下载支持暂停、续传、重试，可把模型搬到任意盘；更新手动一键，不后台偷跑。

---

## 三、硬件要求：最低门槛与理想配置

官方给出的最低要求如下（原文表格整理）：

| 项目 | Windows / Linux | macOS |
|---|---|---|
| 显卡 | 4GB 显存，NVIDIA 或 AMD；**理想 8GB** | Apple Silicon，M1 及以后 |
| 内存 | 8GB；**理想 32GB** | 8GB 统一内存 |
| 系统 | Windows 10/11；Linux（Ubuntu 22.04+、Debian 12+、Fedora 36+ 或同类） | macOS 13 或更新 |
| CPU | 支持 AVX2：Intel 酷睿第 4 代或更新，或任意 AMD 锐龙 | 芯片自带 |
| 硬盘 | SSD，Qwen 4 或 LFM2.5 需 5–49GB，DeepSeek 需 236GB | SSD，5–49GB |
| 跑 DeepSeek V4.1 Flash | 8GB 显卡 + 16GB 内存 + NVMe 硬盘 | 暂不支持 |

补充几条 README 里散落但很关键的细节：

- 引擎走 **Vulkan**，所以 NVIDIA 和 AMD 都行，但需要显卡驱动支持 **Vulkan 1.3**；
- 官方测试过的三台机器：RTX 3060（8GB）、RX 6600（8GB）、Mac mini M4（16GB 统一内存）；
- **Intel 芯片的 Mac 不支持**，必须是 Apple Silicon；
- DeepSeek V4.1 Flash **目前只支持 Windows 和 Linux**，Mac 上只能跑 Qwen 4 和 LFM2.5；
- 游戏本（比如 RTX 4060 Laptop 8GB）正是它瞄准的设备，官方建议插电使用。

### 为什么说 8GB 是很现实的一档

README 引用了 Steam 硬件调查（2026 年 11 月）的统计：游戏电脑里 **8GB 显存占 35%，是所有档位里最多的**，后面是 12GB 的 20.8% 和 16GB 的 17.1%。项目作者的原话大意是：AI 圈都在为 24GB 的显卡做东西，可真正装在大家机箱里的是 8GB 这一张。

![Steam 硬件调查：8GB 显存显卡占 35%，为各档位最高。图片来源：LocalMaxxer README 引用 Steam Hardware Survey（2026 年 11 月）](https://raw.githubusercontent.com/zlinke-zhao/zlinke/main/docs/images/localmaxxer-steam-8gb.jpg)

---

## 四、跑起来多快：官方速度表全解读

先说明单位：**tok/s** 指每秒生成的 token 数，数字越大越快。100 tok/s 左右时，屏幕上的字是肉眼可见地往下滚。

### Qwen 4 在 Windows / Linux 上的速度（按显卡）

| 显卡 | 显存 | 带宽 | 聊天 tok/s | Agent tok/s | 预填充 tok/s |
|---|---|---|---|---|---|
| RTX 3060 | 8GB | 240 GB/s | 100 | 70 | 240 |
| RX 6600 | 8GB | 224 GB/s | 100 | 70 | 240 |
| RTX 4060 | 8GB | 272 GB/s | 115 | 80 | 270 |
| RX 7600 | 8GB | 288 GB/s | 120 | 85 | 290 |
| RTX 3060 | 12GB | 360 GB/s | 150 | 105 | 360 |
| RTX 5060 Ti | 16GB | 448 GB/s | 185 | 130 | 450 |
| RX 7800 XT | 16GB | 624 GB/s | 260 | 180 | 620 |
| RTX 5070 Ti | 16GB | 896 GB/s | 375 | 265 | 900 |
| RTX 3090 | 24GB | 936 GB/s | 390 | 275 | 940 |
| RX 7900 XTX | 24GB | 960 GB/s | 400 | 280 | 960 |
| RTX 4090 | 24GB | 1,008 GB/s | 420 | 295 | 1,010 |
| RTX 5090 | 32GB | 1,792 GB/s | 745 | 520 | 1,790 |

从这张表能读出三件事：

1. **四张 8GB 卡的速度在同一量级**：聊天 100–120 tok/s，分属两代、两家，用不着为了跑 AI 去换卡；
2. **Agent 模式比聊天慢三成左右**：它要边想边调工具、还要回头读结果，但仍够用；
3. **显存越大、带宽越高，提升越明显**：但那是另一档预算的事了，8GB 这档的定位本来就是「够快能用的入门」。

![LocalMaxxer 官方速度数据：8GB 显卡上 Qwen 4 与 DeepSeek V4.1 Flash 的 tok/s 对比。数据来源：项目官方 README，2026-12-30 核对，非本机实测](https://raw.githubusercontent.com/zlinke-zhao/zlinke/main/docs/images/localmaxxer-speed-chart.jpg)

### Qwen 4 在 Mac 上的速度

| 芯片 | 带宽 | 聊天 tok/s | Agent tok/s |
|---|---|---|---|
| M1 | 68 GB/s | 23 | 16 |
| M2、M3 | 100 GB/s | 33 | 23 |
| M4 | 120 GB/s | 40 | 28 |
| M5、M3 Pro | 150 GB/s | 50 | 35 |
| M1 Pro、M2 Pro | 200 GB/s | 65 | 45 |
| M4 Pro | 273 GB/s | 90 | 65 |
| M5 Pro | 307 GB/s | 100 | 70 |
| M1 Max、M2 Max | 400 GB/s | 135 | 95 |
| M4 Max | 546 GB/s | 180 | 125 |
| M5 Max | 614 GB/s | 205 | 145 |
| M1/M2/M3 Ultra | 800 GB/s | 265 | 185 |

官方举例：Mac mini M4（16GB 统一内存）用 Qwen 4 写代码约 40 tok/s，做 Agent 任务 25–30 tok/s。

### DeepSeek V4.1 Flash：700B+ 参数放进普通电脑

这是 0.3.0 版本主推的能力：在 **16GB 内存 + 8GB 显卡**的电脑上跑 7000 亿参数以上的模型。

| 模式 | 速度 | 说明 |
|---|---|---|
| Turbo 峰值 | 30 tok/s | 网页和样式类任务 |
| Turbo 常规 | 15–20 tok/s | 代码和聊天 |
| 关闭 Turbo | 1–3 tok/s | 原样模型，需 NVMe 硬盘 |

Turbo 是输入框下方那个闪电按钮，默认开启。关掉以后就是未经加速的原模型，适合「有时间慢慢等」的场合。

---

## 五、8GB 为什么能跑 350 亿参数

Qwen 4 35B-A3B 是一个**混合专家（MoE）模型**：总共 350 亿参数，但每生成一个 token 只用到其中约 30 亿。它有 40 层，每层 256 个专家，每个 token 只用 8 个专家加 1 个共享专家。

LocalMaxxer 的做法是：

| 机制 | 说明 |
|---|---|
| 专家缓存 | 把每层最常用的专家留在显存里，而不是把整层搬上显存 |
| 按会话排序 | 缓存会根据当前对话重新排序 |
| GPU 与 CPU 同时算 | CPU 计算其余专家的同时，GPU 也在工作，谁都不闲等 |
| PCIe 流式传输 | 长提示词把专家流式送到显卡，预填充依然快 |
| Turbo | 小模型先猜几个 token，大模型一次性核对 |

这也解释了 DeepSeek 的思路：最热的部分留在显卡上，其余从 SSD 流式读取，边读边写。

---

## 六、按内存选模型：下载多大、能跑多快

官方给了一张对照表：

| 内存 | 推荐模型 | 速度 | 预填充 |
|---|---|---|---|
| 8GB | LFM2.5 8B-A1B（5.2GB） | 150 tok/s | — |
| 16GB | Qwen 4 Compact 2-bit（23.4GB） | 100 tok/s | 120 tok/s |
| 24GB | Qwen 4 Standard 4-bit（32.9GB） | 100 tok/s | 240 tok/s |
| 32GB | Standard 4-bit 或 High 5-bit（42.4GB） | 100 tok/s | 240 tok/s |
| 64GB | 最高 8-bit（49GB） | 100 tok/s | 240 tok/s |

下载体积一览（README 原文）：

- **软件本体**：91–120MB；
- **Qwen 4**：23.4GB（2-bit）/ 32.9GB（4-bit）/ 42.4GB（5-bit）/ 49GB（8-bit），Turbo 另加 790MB；
- **DeepSeek V4.1 Flash**：235.9GB（含 Turbo）；
- **LFM2.5**：5.2GB；
- **Qwen-Image-2.1 Turbo**：4-bit 9.9GB / 8-bit 13.3GB。

首次启动时，软件会测你的 CPU、内存和显卡，标出最合适的模型并开始下载；之后随时可以切换。模型文件全部来自 Hugging Face。

---

## 七、安装与卸载：按官方说明走一遍

### 安装包方式

| 系统 | 体积 | 步骤 |
|---|---|---|
| Windows 10/11 | 110MB | 双击安装包 → 选文件夹 → 点 Install，不需要管理员权限 |
| macOS | 91MB | 仅 Apple Silicon、macOS 13+；打开后把图标拖进「应用程序」，首次打开需在「系统设置 → 隐私与安全性」里点「打开」 |
| Linux | 120MB | 在下载目录开终端，运行 `sh LocalMaxxer-linux-x64.run` |

### 命令行一键安装

| 系统 | 命令 |
|---|---|
| Windows（PowerShell） | `irm https://github.com/LocalMaxxer/LocalMaxxer/raw/main/install.ps1 \| iex` |
| macOS / Linux | `curl -fsSL https://github.com/LocalMaxxer/LocalMaxxer/raw/main/install.sh \| sh` |

### 卸载

- **Windows**：设置 → 应用 → LocalMaxxer → 卸载；
- **macOS**：终端运行 `bash /Applications/LocalMaxxer.app/Contents/Resources/uninstall.sh`；
- **Linux**：终端运行 `sh ~/.local/share/LocalMaxxer/app/uninstall.sh`。

卸载前都会问你要不要保留已下载的模型和聊天记录，你自己的文件不会被动到。

### 模型与聊天存哪儿

| 系统 | 模型 | 聊天与设置 |
|---|---|---|
| Windows | `%LOCALAPPDATA%\LocalMaxxer\models` | `%APPDATA%\LocalMaxxer` |
| macOS | `~/Library/Application Support/LocalMaxxer/models` | 同目录 |
| Linux | `~/.local/share/LocalMaxxer/models` | `~/.config/LocalMaxxer` |

在设置里可以把模型移到任何文件夹或硬盘。

---

## 八、隐私与安全：本地到什么程度

- **彻底离线**：没有账号、没有订阅、没有云；模型下载完之后可以完全断网使用；
- **磁盘加密**：聊天和任务用 AES-256-GCM 加密存盘，密钥由你的 PIN 通过 scrypt 派生；
- **只在内存解密**：聊天内容只在内存里解密；
- **擦除**：连续输错三次 PIN 会清空全部数据，设置里另有紧急擦除按钮；
- **下载校验**：每个模型文件锁定到确切版本，并用 SHA-256 校验；
- **联网的四种情况**：下载模型、点击检查更新、使用你开启的联网工具、加载你做的网页从网络上拉取的资源。

PC Maxxer 的边界也要说清楚：它读的是当前窗口的控件列表（按钮、输入框、文本），不截屏、不落盘；按 Esc 随时停；删除、发送、发布、购买、安装、打开命令行前会问你，并且从不输入密码。语音模式下，Whisper 在本机把语音转成文字，音频用完即丢。Mac 上首次使用需要在「辅助功能」里授权一次（语音还要麦克风权限）。

---

## 九、和网页版 Kimi、DeepSeek 这些云端服务比，差在哪

先把话说清楚：**两边不是同一层东西**。Kimi、DeepSeek 网页版是云端服务，模型跑在对方的机房里，你按月或按量付费；LocalMaxxer 是把模型搬回你自己的硬盘和显卡。所以不比「谁更聪明」这种笼统的问题，分项看：

| 对比项 | 网页版（Kimi、DeepSeek 等） | 本地 LocalMaxxer |
|---|---|---|
| 费用 | 免费档有次数或功能限制，用得多要订阅或按量付费 | 开源免费，模型下载后不按月交钱 |
| 联网 | 必须联网 | 模型下好后可断网 |
| 资料去向 | 内容上传到服务商服务器 | 留在自己的硬盘和显卡里 |
| 模型能力 | 云端旗舰模型，持续更新 | Qwen 4 35B-A3B、DeepSeek V4.1 Flash（700B+）等，取决于硬盘和内存 |
| 速度 | 服务端算力，通常稳定 | Qwen 4 约 100–120 tok/s；DeepSeek 开 Turbo 15–30 tok/s；官方数据 |
| 上下文 | 由服务商决定 | 4K–1M，取决于内存；8GB 显卡上 256K 仍保持速度 |
| 上手 | 打开网页就能用 | 要装软件、下模型，硬盘留几十到几百 GB |
| 附加能力 | 各家不同，通常要另外买 | 自带 Agent、图像、视频、定时任务、技能，全部本地 |

怎么判断有没有可比性，给几条实在的：

- **日常查资料、赶稿、问最新消息**：云端更省事，模型也是最新的；
- **材料不宜外传、要断网用、天天高频用**：本地这套更有价值；
- **对回答质量要求极高**：8GB 上跑的 Qwen 4 是 35B 级的 MoE，日常问答、写代码、改稿够用，但不要指望它样样超过云端最大模型；
- **想试 700B+ 的 DeepSeek V4.1 Flash**：能跑，但要有 236GB 的 NVMe 空间和耐心，Turbo 下 15–30 tok/s，关掉只剩 1–3 tok/s。

---

## 十、怎么让它更快一点

1. 把软件和模型放在**内置 NVMe 硬盘**上（对 DeepSeek 尤其重要）；
2. 关掉不需要的浏览器标签、游戏、剪辑软件，腾出内存；
3. 只是聊天就把 Tools 关掉，需要读写文件、开终端、联网时再开；
4. 上下文别一上来就拉满，32K 对多数对话够用；聊长了点上下文环选 Compact chat；
5. 刚切换模型后给它约 2 分钟，新模型还在后台加载；
6. 同一个对话持续聊——第一句回复最慢，缓存建起来后会越来越快。

---

## 十一、适合谁，不适合谁

**值得马上试的人：**

- 手里是 RTX 3060 / RTX 4060 / RX 6600 / RX 7600 这类 8GB 显卡的台式机或游戏本用户；
- 经常处理合同、病历、学生作文、公司代码等不宜上传的材料；
- 每天都在用 AI，想算一笔「按月订阅 vs 一次装好」的账；
- 想玩 Agent、本地出图、写代码出视频，又不愿拿线上账号去冒险的人。

**可以先等等的人：**

- 只有集成显卡或显存不到 4GB，没到官方最低门槛；
- 用量很小、网页版免费额度就够；
- 追求最强模型能力、不愿折腾模型档位；
- 硬盘腾不出四五十 GB（想试 DeepSeek 则要 236GB）；
- 用 Intel 芯片的 Mac，或者想在 Mac 上跑 DeepSeek。

---

## 十二、常见问题（据官方 README 整理）

**Q：8GB 显卡真的能跑 Qwen 4 吗？**
能。官方数据是 Qwen 4 35B-A3B 在 RTX 3060、RTX 4060、RX 6600、RX 7600 上跑到 100 tok/s，游戏本也算在内。

**Q：跑 DeepSeek V4.1 Flash 要什么配置？**
8GB 显卡、16GB 内存、236GB 空闲 SSD 空间（最好 NVMe），仅限 Windows 和 Linux。

**Q：Mac 能跑吗？**
Apple Silicon（M1 及以后）+ macOS 13 以上都行，通过 Metal 用芯片的图形核心。8GB 统一内存跑 LFM2.5，16GB 跑 Qwen 4 Compact，24GB 以上可以上 Standard 4-bit。

**Q：Mac 提示无法验证开发者怎么办？**
点「完成」，进「系统设置 → 隐私与安全性」，在 LocalMaxxer 旁点「仍要打开」，只需一次。

**Q：NVIDIA 和 AMD 都支持吗？**
都支持，引擎基于 Vulkan，需要驱动支持 Vulkan 1.3，不需要 CUDA 或 ROCm。

**Q：能联网搜索、做研究吗？**
能。打开 Tools 后会搜索 DuckDuckGo、Bing 或 Brave，在内置浏览器打开最佳结果并附来源，搜索请求直接从你的电脑发往搜索引擎。

**Q：会把我的数据传到哪儿吗？**
不会。聊天、文件、任务都留在本机；只有四种情况联网（见第八节）。

**Q：支持哪些模型？**
官方列出的有 Qwen 4 35B-A3B（四个量化档位）、DeepSeek V4.1 Flash（1214）、LFM2.5 8B-A1B（面向只有 8GB 内存的机器）、Qwen-Image-2.1 Turbo（出图，4-bit 与 8-bit 两档）。

---

## 十三、写在最后

LocalMaxxer 是一个很年轻的项目：2026 年 12 月 15 日建仓，到 12 月 30 日已经在 GitHub 上拿到 1,174 个 Star（下午复核值）。它的价值不在于「颠覆云端」，而在于把「8GB 显卡到底能跑到什么程度」这件事，用一张张数字表摆在了明面上：

- 四张常见 8GB 显卡跑 Qwen 4，聊天 100–120 tok/s，Agent 70–85 tok/s；
- DeepSeek V4.1 Flash 这种 700B+ 的模型，也能在 8GB 显卡 + 16GB 内存上跑到 15–30 tok/s；
- 安装包 91–120MB，装完点几下就完事，模型按内存自动推荐档位。

需要提醒的是：本文所有速度、显存、内存、体积数字均来自项目官方 README 与 GitHub 公开信息，核对日期为 2026 年 12 月 30 日，**属于整理与转述，并非在本机实测**。项目迭代很快，版本号和硬件要求可能随时变化，动手前请以项目最新 README 与你自己的实测结果为准。显卡驱动、内存大小、电源模式都会影响实际速度。

本文为个人整理的使用观察，不代表任何公司立场。

---

**标签：** #LocalMaxxer #本地部署 #本地大模型 #8GB显存 #Qwen4 #DeepSeekV41Flash #开源工具 #AI工具评测

**热词：** 本地部署大模型、8GB 显卡跑大模型、LocalMaxxer 评测、Qwen 4 本地运行、DeepSeek V4.1 Flash 本地部署、离线 AI 助手、消费级显卡跑 AI
