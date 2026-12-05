---
title: "8GB 显存跑大模型：Strata 评测，官方把门槛写到了 6 GiB"
date: "2026-12-05"
category: "评测"
tags: ["Strata", "本地部署", "8GB显存", "RTX 4060", "开源工具", "AI工具评测"]
description: "Strata 是一款把本地大模型门槛压到 6 GiB 显存的开源推理工具。本文从工作原理、模型选型、安装体验、社区性能基准四个角度做完整评测，并给出 8GB 显存设备的实际配置建议。"
---

# 8GB 显存跑大模型：Strata 评测，官方把门槛写到了 6 GiB

> 本地跑大模型最容易被含糊过去的，就是「到底多大显存够用」。多数 README 写「支持消费级显卡」，然后让你自己猜。Strata 直接把「6 GiB 显卡可启动」写进了表格，这是它最值得聊的地方。

---

## 一句话结论

**Strata（github.com/Niko1221/Strata）是一款开源本地推理工具，MIT 协议，2026 年建仓，12 月 5 日约 5.1 万 Star，仍在活跃提交。** 它把通常要几百 GB 显存才能跑的模型，拆到显卡、内存、固态硬盘三处协同承担，官方标注最低 **6 GiB 显存**即可启动，另一款 Inkling-2-Mini 甚至写着 4 GiB 起步。

对显存 8GB 的笔记本来说，它值得认真看一眼——不是因为「能跑」这个说法新鲜，而是因为它把门槛、模型包体积、硬件支持范围都摆到了明面上，可核对。

---

## 它凭什么敢说 6 GiB 就够

官方的「How it works」文档给了解释。这里用大白话讲一遍。

这类大模型内部不是一整块，而是一大群「小专家」。文档里的模型有 **24,576 个专家**，每生成一个词，实际只用到其中 **10 个**。既然如此，就没必要把所有专家都塞进显存。

Strata 的分工是这样的：

| 部件 | 负责什么 |
|------|---------|
| 显卡显存 | 注意力计算、最常被调用的那批专家缓存、KV 缓存。多 1 GB 显存大约能多缓存 700 个专家 |
| 内存 | 放全部 24,576 个专家。显卡里没有的，由 CPU 就地算，和显卡同时进行 |
| 固态硬盘 | 放一张约 28.8 GB 的查找表，每生成一个词只读其中几行 |

官方还用了「猜测—校验」的办法提速：模型自带一个小球手先猜后面几个词，大模型一次性把猜测全验完，猜对的直接采用。据文档说明，质量与逐个生成一致，速度提升约 **1.6–1.8 倍**。读长文本时按最多 8,192 token 分块处理，官方给出的读入速度超过 1,000 token/秒。

这套思路不算新鲜，但把它做成一键安装、并且明确告诉你「6 GiB 能启动、12 GiB 更顺」，在工程完成度上就不一样了。

---

## 模型怎么选：先看官方标注，再看自己钱包

Strata 支持的模型家族不少，这里挑和 8GB 显存最相关的几组。数据来自项目 README，2026 年 12 月 5 日核对。

| 模型 | 包 | 体积 | 官方标注的适配硬件 |
|------|-----|-----:|------|
| Qwen4-35B-A3B | Strata Compact | 11.49 GB | 12 GiB 显卡；**每个包 6 GiB 可启动** |
| Qwen4-35B-A3B | Strata Balanced | 22.64 GB | 24 GiB 显卡 |
| Inkling-2-Mini | SQ-10 | 10.47 GB | 12 GiB 显卡；**4 GiB 可启动** |
| Inkling-2-Mini | SQ-15 | 14.35 GB | 16 GiB 显卡 |
| Inkling-2-Mini | SQ-20 | 19.37 GB | 24 GiB 显卡 |
| Hy4-Flash | SQ-64 / 96 / 128 | — | 8 / 12 / 16 GiB 显卡，按内存大小选 |
| Qwen3.8-Flash-Next | Q2_0 等多个量化版本 | 差异大 | 官方建议按内存对照表选 |

注意「适配」和「可启动」是两回事。官方说 Compact 包是给 12 GiB 显卡准备的，但 6 GiB 也能起来，差别在速度和能开多长的上下文。买不起大显卡的人，看的是后面那句。

硬件支持面也铺得比较开：NVIDIA GeForce RTX 20 / 30 / 40 / 50 系，AMD Radeon RX 7700 / 7800 / 7900 与 RX 9060 / 9070，Intel Arc（Linux），Apple Silicon M1 及以上，AMD Ryzen AI Max，以及 NVIDIA DGX Spark。AMD RX 6800 / 6900 标为实验性支持。

---

## 安装体验：脚本比想象中规矩

实测环境是一台 RTX 4060 Laptop 笔记本，显存 8188 MiB（检查时空余 6919 MiB），驱动 580.88，内存 64 GB，E 盘剩余约 169 GB。

Strata 提供桌面安装包和命令行脚本两种入口。命令行在 Windows 上是一句 PowerShell：

```powershell
irm -TimeoutSec 120 https://github.com/Niko1221/Strata/releases/latest/download/install.ps1 | iex
```

不想动系统盘，可以先用两个环境变量指定位置：

```powershell
$env:STRATA_DATA_DIR = 'E:\AI\Strata'
$env:STRATA_NO_PATH = '1'
& 'E:\tmp\strata-install.ps1'
```

第一个把程序放进 E 盘，第二个不改 PATH——代价是以后每次调用都要写完整路径。脚本会依次识别显卡、下载终端包、校验 SHA-256、校验发布签名，完成后占用约 206 MB。

```
Strata Terminal installer
  This computer: Windows AMD64 (windows-x86_64), graphics: NVIDIA GeForce RTX 4060 Laptop GPU
  Terminal 0.1.75.0 (61 MB)
Downloading...
  Checksum ok.
Checking the release's signature...
  Signature ok.
Installed. Run: strata launch
```

真正启动模型时，还会先单独下载对应模型的专用引擎。这一步同样有签名和逐文件校验，而且引擎要**自己先启动一遍**才算安装完成：

```
Downloading the engine for Inkling-2-Mini 0.1.73 (446 MB)
Checking the package signature and every file
Test-starting the engine for Inkling-2-Mini 0.1.73
Engine for Inkling-2-Mini 0.1.73 (cuda) is installed.
```

「下载完先跑一次」这个设计值得夸一句。至少不会出现装完一用就崩，还得回头查是哪个文件坏了。

---

## 选型建议：先用 --plan 问，别急着下

Strata 支持好几个模型家族，不同量化版本的下载体积能从 10 GB 跨到 68 GB。下错一卷，时间和流量都白搭。

`strata launch --plan` 可以在**不下载任何东西**的前提下，把某个模型的下载量、磁盘需求和启动参数问出来：

```powershell
& 'E:\AI\Strata\terminal\current\bin\strata.cmd' launch --plan --model sq-10 --context 32768 --vision off --output json
```

在同机上把几个候选问了一遍，结果是这样的：

| 候选模型 | 下载量 | 判断 |
|---------:|-------:|------|
| Qwen3.8-Flash-Next Q2_0 | 68.5 GB | 太大，放弃 |
| Qwen4-35B-A3B Compact | 23.4 GB | 备选 |
| Ornith-1.5-35B-A3B Q4_K_M | 21.7 GB | 备选 |
| Inkling-2-Mini SQ-15 | 15.0 GB | 备选 |
| **Inkling-2-Mini SQ-10** | **10.5 GB** | **8GB 显卡下的稳妥选择** |

`--vision off` 是关掉图片输入，省掉视觉模块的下载；32K 上下文应付日常问答和写代码够用。选 SQ-10 的理由很直接：官方标注这个家族 4 GiB 显卡可启动，包又相对小，本机 64 GB 内存足够接住放不进显存的部分。

---

## 性能参考：社区数据，不是本机跑分

项目仓库维护了一份社区基准报告集（`docs/COMMUNITY_BENCHMARKS.md`），收录了各种硬件上的实测。摘两条有代表性的，方便你对照自己的机器——**以下是社区公开报告，不是本机实测，且官方注明基准协议仍处于草案阶段**：

| 硬件与配置 | 社区报告结果 |
|-----------|------------|
| AMD Radeon VII 16 GB，Qwen4-35B-A3B UD-IQ3_XXS，32K 上下文（2026-12-04） | 短对话 decode 49.9 tok/s，首 token 0.55 秒；4K prompt 478.9 tok/s，16K prompt 515.1 tok/s |
| RX 9070 16 GB，Flash-Next IQ3_XXS，131K 上下文（2026-10-10） | decode 58.7 / 57.9 / 57.9 tok/s；prompt 586 / 804 / 833 tok/s（4K / 33K / 130K） |
| RTX 3060 12 GB，Flash-Next 多档量化（2026-10-09） | 128 到 128K token 的 prompt 扫描，含召回、HumanEval、缓存与并发检查 |

报告里还有 Tesla、MI50、Intel Arc、Strix Halo 等一堆配置，包括双卡分层和 8GB 显卡组合。这些数字说明两件事：一是 16 GB 级别的显卡已经能跑到可用速度；二是不同硬件、不同上下文长度差异极大，别拿别人的数字当自己的预期。

仓库还提供 `strata bench run`，按固定提示词跑标准测试并输出 `results.json`，想公开自己的数据可以按格式投稿。

---

## 接进你已经在用的工具

装完模型，Strata 会暴露 OpenAI 和 Anthropic 兼容的 API。`strata connect` 会直接给出各工具的接入说明，官方点名的包括 Claude Code、Codex CLI、OpenCode、Hermes Agent、OpenClaw 等。

这意味着它不只是「一个聊天窗口」，还能当成本地后端，给编码 Agent 提供不经过云端的接口。对数据不能出本机、或者不想按 token 付费的场景，这条链路比聊天本身更有价值。

---

## 一个容易踩的坑

下载模型时，别自作主张给启动命令加 `--data-dir`。

Strata 的续传靠模型目录里的三个文件：`.part`（已下载数据）、`.part.chunks`（分片完成记录）、`.part.src`（下载地址与校验值）。一旦把数据目录指到新位置，程序找不到断点文件，就会从头开始下——十几个 GB 重来一遍。

正确顺序是：先按原路径把模型下载完并跑通，需要搬家时再用官方的 `strata models move` 迁移。

---

## 适合谁，谁可以再等等

**适合：**

- 显存 8GB 上下、内存 16 GB 以上，想在本机跑模型又不想折腾参数配置的人
- 需要离线环境，或数据不能出本机的开发者
- 想给 Claude Code、Codex 这类工具配一个本地接口的人
- 手里是 AMD 或 Intel Arc 显卡，终于等到统一支持的人

**可以再等等：**

- 显存小于 4 GB 的设备
- 指望它替代云端旗舰模型的人—— quantized 模型的输出质量终究有差距
- 只想偶尔聊两句的人，装十几个 GB 的模型不划算

---

## 写在最后

Strata 最值得记住的不是某个跑分，而是它把「本地跑大模型」这件模糊的事，拆成了可以逐项核对的硬件门槛、模型体积和社区报告。6 GiB 这个数字摆出来，比一百句「消费级显卡友好」都管用。

项目仍在快速迭代，版本号、模型包体积和 Star 数都会变，操作前请以官方仓库当时的说明为准。文中的硬件要求、模型体积与性能数据来自项目 README、官方文档和社区基准报告；安装过程来自本机实际命令输出。社区基准非本机实测，已在上文标注。

---

**标签：** #Strata #本地部署 #8GB显存 #RTX4060 #开源工具 #AI工具评测

**热词：** 本地大模型、8GB显存跑模型、Strata评测、Inkling-2-Mini、离线AI、消费级显卡部署
