---
title: "8GB 显存本地跑大模型：Strata 安装实录与选型对比（上篇）"
date: "2026-12-05"
category: "评测"
tags: ["Strata", "本地部署", "8GB显存", "RTX 4060", "开源工具", "AI工具评测"]
description: "在一台 RTX 4060 Laptop 8GB 笔记本上真实安装 Niko1221/Strata：程序与专用引擎装好并通过签名校验，SQ-10 模型下载到 63% 时暂停。含四个候选模型的选型对比、断点续传踩坑和当前进度，推理实测待续。"
---

# 8GB 显存本地跑大模型：Strata 安装实录与选型对比（上篇）

> 这篇文章只写已经发生的事：程序装好了，引擎装好了，模型下到六成停下了。至于模型回答得快不快、好不好用，得等下载完再测。先把过程和坑记下来，省得下次重踩。

---

## 一句话结论

**Strata 的安装流程比想象中规矩：官方脚本会校验 SHA-256 和签名，引擎还会先自己启动一次再算装好。** 对 8GB 显存的笔记本，它不是唯一选择，但它是目前少数把「最低 6 GiB 显卡可启动」直接写进 README 的项目。

**现在到哪一步了：** 程序和引擎都已装好；SQ-10 模型下载约 6.14 / 9.75 GiB（63%），按用户要求暂停，明天换有线网络续传。**推理效果、速度、显存占用，本篇一概不写**——没跑就是没跑。

---

## 为什么挑了这个项目

Strata 是 12 月 5 日 GitHub AI 工具雷达收录的项目之一，仓库 `Niko1221/Strata`，当天约 5.1 万 Star，仍在活跃提交。

吸引人的地方只有一条：**官方 README 明确写了「Qwen4-35B-A3B 系列每个包都能在 6 GiB 显卡上启动」，另一款 Inkling-2-Mini 甚至写着 4 GiB 显卡就能起步。**

这句话的价值在于，它把「本地跑大模型」从一句口号变成了可核对的硬件门槛。多数项目的 README 只会说「支持消费级显卡」，然后让你自己猜 8GB 够不够。

---

## 本机环境

| 项目 | 实际配置 |
|------|---------|
| 笔记本显卡 | NVIDIA GeForce RTX 4060 Laptop GPU |
| 显存 | 8188 MiB（检查时空余 6919 MiB） |
| 驱动 | 580.88（支持 CUDA 13） |
| 内存 | 64 GB |
| 系统盘之外 | E 盘剩余约 169 GB |
| 安装目标 | `E:\AI\Strata` |

这套配置刚好卡在「能试」的边上。显存 8GB，但空闲只有 6.9GB，所以选模型时不能只看标称大小。

---

## 第一步：装程序

Strata 官方给了 PowerShell 一键脚本。咱们不装到默认的 C 盘用户目录，而是指定到 E 盘：

```powershell
$env:STRATA_DATA_DIR = 'E:\AI\Strata'
$env:STRATA_NO_PATH = '1'
& 'E:\tmp\strata-install.ps1'
```

两个环境变量的作用：

- `STRATA_DATA_DIR`：把程序本体放进 `E:\AI\Strata`，不占 C 盘。
- `STRATA_NO_PATH=1`：不改用户 PATH，避免动系统环境。因为不改 PATH，后面调用都得写完整路径。

脚本输出里能看到它做了什么：识别显卡 → 下载终端包 → 校验 SHA-256 → 校验发布签名 → 安装完成。

```
Strata Terminal installer
  This computer: Windows AMD64 (windows-x86_64), graphics: NVIDIA GeForce RTX 4060 Laptop GPU
  Terminal 0.1.75.0 (61 MB)
Downloading...
  Checksum ok.
Checking the release's signature...
  Signature ok.
Installed. Run: strata launch
  (the program is E:\AI\Strata\terminal\current\bin\strata.cmd)
```

装完占用 206 MB。目录里有个 `current` 链接指向版本目录，以后升级不用改调用路径。

---

## 第二步：挑模型，这一步比安装重要

Strata 支持好几个模型家族。为了避免「下了一堆发现跑不动」，先用 `strata launch --plan` 把候选的下载量都问出来，这一步不下载任何东西。

| 候选模型 | 下载量 | 处理 |
|---------:|-------:|------|
| Qwen3.8-Flash-Next Q2_0 | 68.5 GB | 直接放弃 |
| Qwen4-35B-A3B Compact | 23.4 GB | 留作备选 |
| Ornith-1.5-35B-A3B Q4_K_M | 21.7 GB | 留作备选 |
| Inkling-2-Mini SQ-15 | 15.0 GB | 备选 |
| **Inkling-2-Mini SQ-10** | **10.5 GB** | **选它** |

选 SQ-10 的理由很朴素：官方标注这个家族 4 GiB 显卡就能启动，SQ-10 是里面较小的包，而且本机内存 64 GB，够它把放不进显存的部分放在内存里。

预览命令长这样：

```powershell
& 'E:\AI\Strata\terminal\current\bin\strata.cmd' launch --plan --model sq-10 --context 32768 --vision off --output json
```

返回里会写清楚「About 10.5 GB to download」，以及磁盘剩余空间。`--vision off` 是关掉图片输入，省掉一个视觉模块的下载；32K 上下文对日常问答和写代码够用。

---

## 第三步：引擎先装，模型后下

启动命令一跑，Strata 先检查引擎。Inkling-2-Mini 用的是自己的 CUDA 引擎，和 Strata 主程序不是一回事，需要单独下 446 MB。

```
Downloading the engine for Inkling-2-Mini 0.1.73 (446 MB)
Unpacking 0.1.73 windows-x86_64-cuda-cuda13
Checking the package signature and every file
Test-starting the engine for Inkling-2-Mini 0.1.73
Engine for Inkling-2-Mini 0.1.73 (cuda) is installed.
```

注意「Test-starting」这一步：引擎不是下载完就算装好，它要先自己启动一遍。这个设计挺实在，至少不会出现「装完了但一用就崩」。

---

## 第四步：下载模型，然后踩坑

真正启动的命令：

```powershell
$env:STRATA_DATA_DIR = 'E:\AI\Strata'
& 'E:\AI\Strata\terminal\current\bin\strata.cmd' launch --model sq-10 --context 32k --vision off --yes --no-tui --port 8080
```

参数含义：`--yes` 是不再问确认，`--no-tui` 是不开交互界面，只把服务地址打印出来，`--port 8080` 是本地端口。

### 坑一：长下载会撞上执行时限

模型下到一半，我这边所在的执行环境有 10 分钟上限，命令被中断。好在 Strata 的下载是分片的，中断不会从头来。

### 坑二：千万别乱加 `--data-dir`

恢复下载时最容易犯的错，是觉得「模型不该在 C 盘」就顺手加一个 `--data-dir E:\AI\Strata\models`。

**加了它，Strata 会去新目录找断点，找不到就从头下 10.5 GB，前面那 6 GB 白下。** 正确做法是：先按原路径续传，等模型跑通了，再用 `strata models move` 把文件搬到 E 盘。

### 断点文件长什么样

模型目录在 `%LOCALAPPDATA%\Strata\Strata-data\models\inkling-2-mini\`，里面三个文件缺一不可：

| 文件 | 作用 |
|------|------|
| `Inkling-2-Mini-SQ-10.strata.part` | 已下载的数据 |
| `Inkling-2-Mini-SQ-10.strata.part.chunks` | 分片完成记录 |
| `Inkling-2-Mini-SQ-10.strata.part.src` | 下载地址与校验值 |

想看进度，可以直接读 `.chunks` 里的 `done` 字段；Strata 自己也提供 `strata downloads list`，只是这次中断后任务列表是空的，续传靠的是这三个文件。

---

## 当前进度（截至 2026-12-05 20:07）

| 项目 | 状态 |
|------|------|
| Strata Terminal v0.1.75.0 | 已装好，`E:\AI\Strata`，206 MB |
| Inkling-2-Mini 引擎 0.1.73 | 已装好，签名与逐文件校验通过 |
| SQ-10 模型 | 约 6.14 / 9.75 GiB（63%），断点保留 |
| 本地推理服务 | 未启动过 |
| 速度、显存占用、回答质量 | 未测，不做评价 |

明天换有线网络续传，跑通之后会补下篇，把真实的 token 速度、显存峰值和几个问答结果放上来。

---

## 适合谁，暂时别急的是谁

**适合：** 显卡显存 8GB 以内、内存 16GB 以上、想在本机跑模型又不想碰复杂命令行配置的人；想给 Claude Code、Codex 这类工具配一个本地 OpenAI 兼容接口的人。

**暂时别急：** 想马上知道「8GB 显卡跑大模型到底快不快」的人——这篇还没有答案；显存小于 4GB 的人；指望它替代云端旗舰模型的人。

---

## 写在最后

这是一次安装与选型的记录，不是完整评测。文中所有数字都来自本机的实际命令输出和项目官方文档；模型效果部分没有数据，所以不写。项目仍在快速迭代，版本号和下载量都会变，以你操作时官方仓库为准。

---

**标签：** #Strata #本地部署 #8GB显存 #RTX4060 #开源工具 #AI工具评测

**热词：** 本地大模型、8GB显存跑模型、Strata安装教程、Inkling-2-Mini、离线AI、消费级显卡部署
