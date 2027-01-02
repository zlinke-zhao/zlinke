---
title: "WeKnora 详细评测：把资料放进自己的电脑，让 AI 按文档回答、干活、整理成 Wiki"
date: "2027-01-02"
updated: "2027-01-02"
category: "评测"
tags: ["WeKnora", "本地知识库", "RAG", "Ollama", "开源知识管理", "Docker", "AI工具评测"]
description: "腾讯开源的知识框架，把 RAG 问答、Agent 多步任务与自动 Wiki 合在同一批资料上。本文核清标准版与 Lite 单文件版的差异、31 家模型接入、数据源同步、部署命令与权限边界，Star 40,761（2027-01-02）。"
---

![WeKnora 封面：把一堆资料丢进电脑，让 AI 只按你的资料回答](https://raw.githubusercontent.com/zlinke-zhao/zlinke/main/docs/images/cover-06-weknora.jpg)

这是「把 AI 装进自己电脑」系列第 6 篇的详细版。公众号发的是速览，这里把部署形态、命令、数据源和常见坑写全，方便真动手时对着查。

## 一、先给三个判断

- **能做什么**：把散落的文档汇成一个可查询的知识库，同一批资料同时支撑三种用法——RAG 带出处问答、Agent 多步任务与工具调用、自动整理成带知识图谱的 Wiki。
- **要什么配置**：标准版 Docker Compose 官方建议 4 核 CPU / 8 GB 内存起步（docreader 内含 LibreOffice、Playwright，比较吃内存），磁盘按知识库规模预留；Lite 单二进制版是 SQLite（FTS5 + sqlite-vec）+ 内存队列，零外部依赖，默认仅本机访问。框架本身不依赖显卡，若配本地 Ollama 模型，显存和内存取决于所选模型，官方未给统一最低显存。
- **花多少钱**：MIT 许可，框架免费；模型用本地 Ollama 或任意 OpenAI 兼容 API，算力与调用费各自承担。

版本口径：v0.9.3（2026-12-25 发布），Star 40,761，仓库创建于 2025-07-22，核对日期 2027-01-02（GitHub API）。**本节与以下功能描述均来自官方文档整理，非本机实测。**

## 二、三种模式共用一套资料

![WeKnora 三种用法](https://raw.githubusercontent.com/zlinke-zhao/zlinke/main/docs/images/06-modes.jpg)

1. **RAG 查资料**：混合检索（关键词 + 语义）、多模态解析、回答附引用出处。检索分片可以编辑、做 diff 和回滚，回答错了能追到具体是哪一段被检索出来。
2. **Agent 多步干活**：带多步推理与长期记忆；技能可从 ClawHub / SkillHub / Git / ZIP 安装，跑在会话持久化的 Docker / E2B / Cube 沙箱里，带交互式终端和图形桌面；通过 BrowserSkill 扩展能操作用户自己的 Chrome 或 Edge；可逐项开启外部 MCP 服务（含 OAuth）。
3. **Wiki 自动整理**：把文档编成维基条目，建知识图谱，支持回滚。

三者的知识库是同一份，不用为问答、干活、整理分别上传三遍。

## 三、资料怎么进来，模型怎么接

**输入格式**：10 种以上，含 PDF、Word、图片、Excel、XMind；Office 文件由 anydoc 在进程内解析。支持整目录上传并保留目录树。

**自动同步源**：飞书知识库 / 飞书云盘、Confluence、GitLab、腾讯 IMA、Notion、语雀、钉钉文档、Seafile、RSS。

![官方问答界面与引用依据](https://raw.githubusercontent.com/zlinke-zhao/zlinke/main/docs/images/06-weknora-qa.jpg)

**模型目录**：内置 31 家厂商，包含 OpenAI、DeepSeek、通义、智谱、混元、Gemini、MiniMax、NVIDIA、LiteLLM 与 Ollama。本地推理走 Ollama 时默认地址是 `http://host.docker.internal:11434`；也可设 `OLLAMA_OPTIONAL=true` 只告警不阻断，改用云端 API。

**输出渠道**：Web UI、企业微信 / 飞书 / Slack / Telegram、网站嵌入挂件、内置 MCP Server（供 Cursor、Claude 等调用）、带权限范围的 API Key；标准版还有多工作区 RBAC（四种角色、按资源归属、审计日志）与 Langfuse 链路追踪。

## 四、Lite 与标准版对照

| 维度 | Lite 单二进制 | 标准版（Docker / Helm） |
|---|---|---|
| 数据库 | SQLite（FTS5 + sqlite-vec） | ParadeDB（PostgreSQL） |
| 队列 | 内存队列，无 Redis | Redis + Asynq |
| 空间与账号 | 单空间、无需注册 | 多空间、注册登录与组织管理 |
| 共享协作 | 不提供共享空间 | 提供共享空间与空间隔离检索 |
| 文档解析 | 内置 Simple 引擎，可另接 Cloud 等 | 多种引擎可选，含高精度解析 |
| 数据归属 | 完全在本地存储与处理 | 私有化部署时也可留在本地 |
| 网络暴露 | 默认仅本机访问，可选放行 | 按部署与安全策略配置 |
| 适用场景 | 个人 / 离线 / 低资源试用 | 团队协作与完整企业能力 |

![官方 Wiki 与知识图谱界面](https://raw.githubusercontent.com/zlinke-zhao/zlinke/main/docs/images/06-weknora-wiki.jpg)

桌面应用（Wails v2）也在仓库里，但官方标注**尚未正式发布安装包**，目前要源码构建。想先试的个人用户，Lite 单二进制是门槛最低的一档。

## 五、标准版 Docker Compose 安装步骤

```bash
# 1. 前置：Docker 20.10+、Docker Compose v2、Git
git clone https://github.com/Tencent/WeKnora.git
cd WeKnora
cp .env.example .env
# 按注释填好 DB_USER / DB_PASSWORD / DB_NAME、REDIS_PASSWORD、JWT_SECRET、SYSTEM_KEY 等必填项
docker compose pull
docker compose up -d
```

启动后访问：

- Web UI：`http://localhost`
- 后端 API：`http://localhost:8080`
- Langfuse 追踪：`http://localhost:3000`

可选组件用 profile 叠加，例如 `docker compose --profile neo4j --profile minio pull && docker compose --profile neo4j --profile minio up -d`；`full` 可一次开启全部特性。停止用 `docker compose down`。

升级时注意：只跑 `docker compose up -d` 会复用本地缓存镜像，UI 版本可能和下载的 release 不一致；应在 `.env` 里设 `WEKNORA_VERSION`（如 `v0.9.3`）后再 `docker compose pull`。v0.8.2 之前的旧部署要先读对应升级说明。

## 六、这些步骤能不能让 WorkBuddy 代劳

上面那几行命令看着不少，对已经装好 WorkBuddy 的读者来说，完全可以交给它拆开执行。它能读写文件、能调用终端工具，也支持在执行前把计划列出来等你确认。

| 官方步骤 | WorkBuddy 能帮到的程度 | 需要你本人确认或操作 |
|---|---|---|
| 前置：Docker、Compose、Git | 检查系统版本、虚拟化、端口与磁盘空间；下载安装包并尝试静默安装 | Docker Desktop 首次启动的管理员授权、开启系统功能、必要时重启 |
| `git clone` 到本机 | 直接执行，并把目录放到空间充裕的盘，避免默认占系统盘 | 指定安装位置 |
| 复制并填写 `.env` | 复制 `.env.example` 为 `.env`，按你的选择填 `DB_PASSWORD`、`REDIS_PASSWORD`、`JWT_SECRET`、`SYSTEM_KEY`、模型地址等 | 云端 API Key 建议本人填写，勿贴进公开对话 |
| `docker compose pull` / `up -d` | 执行并读日志；遇到端口冲突、镜像拉取失败、WSL2 未启用等照报错排查 | 决定是否把服务端口放行到局域网 |
| 打开 `http://localhost` 配模型 | 检查端口连通性，协助安装 Ollama、拉取模型、导入样本文档并试问一句 | 选本地 Ollama 还是云端 API，确认调用费用 |

可以直接把下面这句话连同第五节那几行命令一起发给它：

> 帮我在 E 盘把 WeKnora 标准版跑起来，模型用本机 Ollama，每一步先告诉我再执行。

如果只想单机先试，改成让它下载 Lite 单二进制、复制 `.env.lite.example` 为 `.env.lite`、改好配置后启动即可，不需要 Docker，故障面也小得多。

**边界要说清**：系统级 UAC 提权、Windows 功能开关和重启必须用户本人操作；资料能否入库、是否使用付费接口属于用户自己的取舍。本节是基于 WorkBuddy 现有能力整理的协作清单，WeKnora 部署本身**非本机实测**，命令与配置项以官方 README、`docs/LITE.md` 和官方安装文档为准。

## 七、Lite 配置的两个细节

- 直接运行 Lite 二进制时会自动读取 `.env.lite`：先找程序所在目录，再找当前目录，无需手动 `source`。复制发行包里的 `.env.lite.example` 为 `.env.lite` 即可开始配置。
- `.env.lite` 是 Lite 唯一的文件配置来源，不再用 `.env` 补充，以免标准版模板里的 `REDIS_ADDR`、Langfuse 凭据意外切走 Lite 的内存队列或打开链路追踪。需要指定其他文件可设 `ENV_FILE`；命令行环境变量优先级高于配置文件。

## 八、和在线知识库 SaaS 的取舍

| 对比项 | 在线知识库 SaaS | WeKnora 自托管 |
|---|---|---|
| 费用 | 按席位 / 容量月付 | 框架免费，服务器与模型自理 |
| 资料位置 | 上传到服务商云端 | 自己电脑或私有环境 |
| 可核查性 | 各家实现不同 | 引用出处 + 分片编辑 / diff / 回滚 |
| 接入面 | 以网页为主 | 网页 + IM 渠道 + 网站挂件 + MCP |
| 上手成本 | 注册即用 | 要装 Docker 或配置 Lite，并接一个模型 |

## 九、官方安全提醒与常见坑

- 官方明确建议：生产部署放在内网或私有网络，不要把服务直接暴露到公网，配置防火墙与访问控制，并定期更新安全补丁。
- 最容易卡住的一步是**没配模型**：Docker 起得来、界面打得开，但问答无结果。先确认 Ollama 已运行，或云端 API Key 与模型名填写正确。
- 标准版内存别按最低配估：docreader 含 LibreOffice 与 Playwright，8 GB 是官方建议的起步值；再开 Milvus / OpenSearch / Langfuse 等可选组件还要加内存。
- ParadeDB 镜像自 v0.22.6-pg17 起 x86 CPU 基线为 x86-64-v2（含 SSE4.2、POPCNT），不再强制 AVX2；其他 ARM 或可选服务的兼容性仍需自行确认。

## 十、适合谁，先别急的是谁

适合：资料量大、回答要能点回原文；资料不方便上云；需要接入企微 / 飞书或内部工具链；已经在本机跑 Ollama。

先等等：偶尔只问两三份文件；完全不想碰 Docker 与 `.env` 配置；想要双击就用的桌面安装包（尚未正式发布）。 不想自己敲命令的，可按第六节把流程和授权分工交给 WorkBuddy，系统提权与重启仍需本人确认。

## 十一、口径与免责

功能、版本、Star、部署形态与硬件建议均取自 WeKnora 官方 README、README_CN、`docs/LITE.md` 与官方安装文档，核对日期 2027 年 1 月 2 日，**非本机实测**。实际内存、磁盘占用与问答效果会随文档规模、解析引擎和所选模型变化，动手前请以官方文档最新版本为准。

项目地址：https://github.com/Tencent/WeKnora
