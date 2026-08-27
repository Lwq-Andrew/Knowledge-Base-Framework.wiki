Welcome to the Knowledge-Base-Framework wiki!
# 个人知识库使用手册

> **文档性质**：通用框架使用说明（非代码契约）。代码级契约以 `schema/*.yaml` 与 `.kb/config.yaml` 为准。
> **适用框架**：个人知识库管家框架（可被 Obsidian 直接打开的本地 Vault）。
> **隐私声明**：本手册为通用说明文档，不含任何本地个人信息、绝对路径或私有内容，可直接提交至公开代码仓库（GitHub 等）。文中 `<VAULT_ROOT>` 表示知识库根目录（即 Obsidian Vault 文件夹），部署时按实际路径替换即可。
> **个人申明**：此个人知识库结合Workbuddy设计，可以使Workbuddy与Obsidian协同管理知识库。如果遇到问题，可以联系个人邮箱：Lwq_Andrew@outlook.com，我会尽力协作。

---

## 目录

1. [知识库介绍说明](#1-知识库介绍说明)
2. [上手指南](#2-上手指南)
3. [与 WorkBuddy 联动使用](#3-与-workbuddy-联动使用)
4. [常见绊脚点与误区](#4-常见绊脚点与误区)
5. [问题解决与规避](#5-问题解决与规避)
6. [知识库管理](#6-知识库管理)
7. [问题汇总报告](#7-问题汇总报告)
8. [与 Obsidian 协同使用](#8-与-obsidian-协同使用)

---

## 1. 知识库介绍说明

本章从认知层面定义知识库"是什么、做什么、在哪用、长什么样"，为后续实操建立统一心智模型。

### 1.1 核心概念

- **知识库（Vault）**：以本地文件夹（`<VAULT_ROOT>`）为载体的个人知识管理系统。其本质是**一个被 Obsidian 直接识别的文件夹**——"文件即真相源"，所有知识都以 Markdown 文件形式落盘，不依赖任何专有数据库。
- **文档即真相源（Document as Source of Truth）**：知识的权威状态永远存于笔记文件本身，而非某个后台进程的内存或缓存。管家（Butler）生成的索引、仪表盘、缓存都属于**派生数据**，可随时从源文件重建。
- **YAML Frontmatter（元数据）**：每篇笔记头部由 `---` 包裹的 YAML 块，承载结构化字段（如 `id`、`type`、`status`、`tags`）。在 Obsidian 中称为 Properties。它是笔记的"身份证"，是分类、检索、关联的依据。
- **Schema 合同（元数据契约）**：`schema/` 目录下的 YAML 文件（如 `resource.schema.yaml`），规定某类笔记**必须有哪些字段、字段取值域（枚举）是什么、可否为空**。管家据此校验与索引，是"规则"的集中定义处。
- **双链与标签（`[[wikilink]]` 与 `#tag`）**：`[[概念A]]` 建立笔记间的显式引用，构成知识图谱；`#tag` 提供跨目录的多维归类。二者与文件夹并列，是主要组织手段。
- **管家（Butler）**：理论上的后台进程，负责扫描、索引、分类、归档、生成首页。当前**未部署独立常驻进程**时，由 WorkBuddy 在对话中按需充当该角色（"只建议、不擅自改写"核心元数据）。
- **独立单元（users）**：`users/` 是与知识库本体严格隔离的特殊区域，自带元数据合同，不参与本体的扫描、索引、分类、清理与图谱。详见 §1.4 与 §3.5。

### 1.2 功能定位

| 维度 | 定位 |
|------|------|
| 核心价值 | 把零散信息（文章、想法、会议、读书、资源）沉淀为**可检索、可关联、可演进**的个人知识资产 |
| 角色分工 | 使用者负责"捕获与判断"；管家负责"扫描、索引、分类建议、整理与呈现" |
| 数据主权 | 全部本地、纯文本、可被任意工具读取；不锁定、不强制云端 |
| 协作模式 | 使用者与 WorkBuddy 通过自然语言指令协同，管家"只建议、不擅自改写"核心元数据 |

### 1.3 适用场景

- **信息捕获**：网页文章、聊天收藏、下载的 PDF、随手想法，先丢进 `resource/inbox/` 或 `users/inbox/`，延迟分类。
- **知识沉淀**：把读过的资料整理成 `knowledge/` 下的概念（concept）、主题（topic）、关系图（moc）。
- **日常记录**：用 `daily/` 写日志、待办、心情。
- **资源管理**：图片 / 音视频等嵌入附件归入 `assets/`，可配 OCR 与缩略图。
- **长期归档**：处理完毕或过期内容进入 `archive/`，保持本体整洁。
- **个人事务隔离**：与知识库本体无关的个人画像、项目、随手记，全部放进 `users/`，互不污染。

### 1.4 整体架构

#### 1.4.1 目录架构

```
<VAULT_ROOT>/                  ← Vault 根（知识库本体 + 独立单元 users）
├─ resource/     原始资源        inbox → docs / media / data
├─ knowledge/    结构化知识      concepts / topics / maps
├─ daily/        每日笔记
├─ templates/    笔记模板        concept / meeting / reading
├─ assets/       嵌入附件        按年份分（如 2026/）
├─ schema/       元数据合同      asset / daily / knowledge / resource（仅本体，不含 users）
├─ archive/      归档区
├─ Home.md       首页仪表盘（可由管家生成）
├─ .kb/          管家运维        config.yaml + cache / index / logs / metadata（可重建）
├─ .obsidian/    Obsidian 配置（首次打开自动生成，勿手改）
└─ users/        ★ 独立单元      inbox / profile / projects / schema（自带合同）
```

#### 1.4.2 分层逻辑

| 层级 | 目录 | 职责 |
|------|------|------|
| 捕获层 | `resource/inbox/`、`users/inbox/` | 只进不出，降低捕获阻力 |
| 加工层 | `knowledge/`、`resource/`（processed 后）、`daily/` | 经分类、抽取、关联形成知识 |
| 资产层 | `assets/` | 多媒体资源及其派生信息（OCR 等） |
| 规则层 | `schema/`（本体）、`users/schema/`（独立单元） | 约束元数据形态 |
| 呈现层 | `Home.md` | 仪表盘，由管家依据索引自动刷新 |
| 运维层 | `.kb/` | 索引、缓存、日志，纯派生，可丢弃重建 |
| 隔离层 | `users/` | 独立单元，不进入上述任一层的管家流程 |

#### 1.4.3 数据流

```
捕获(丢文件) → inbox → [管家扫描] → 校验 frontmatter(对照 schema) → 分类建议 → 使用者确认
   → 抽取/整理为 knowledge → wikilink 关联 → 索引更新 → Home.md 仪表盘刷新
   → 过期/完成 → archive
```

#### 1.4.4 模块说明速查

| 模块 | 关键文件 / 子目录 | 说明 |
|------|-------------------|------|
| 资源 | `resource/{inbox,docs,media,data}` | 原始素材收件箱与分类存放 |
| 知识 | `knowledge/{concepts,topics,maps}` | 概念 / 主题 / 关系图（MOC） |
| 每日 | `daily/YYYY-MM-DD.md` | 按日期命名的日志 |
| 模板 | `templates/{concept,meeting,reading}.md` | 与 schema 配套的笔记骨架 |
| 附件 | `assets/<year>/` | 嵌入媒体，配 OCR / 缩略图 |
| 合同 | `schema/*.schema.yaml` | 本体四份元数据契约 |
| 归档 | `archive/` | 完成 / 过期内容 |
| 首页 | `Home.md` | 仪表盘（管家可生成） |
| 运维 | `.kb/config.yaml` + `.kb/{cache,index,logs,metadata}` | 管家配置与派生数据 |
| 独立单元 | `users/` + `users/schema/user.schema.yaml` | 与本体隔离的个人资源 |

---

## 2. 上手指南

本章面向首次使用者，给出可照做的操作步骤与日常使用流程。

### 2.1 环境准备

1. **安装 Obsidian**：从官网下载并安装，用于浏览、编辑、图谱可视化（详见 §8）。
2. **打开 Vault**：启动 Obsidian → "Open another vault" → 选择 `<VAULT_ROOT>` 文件夹。首次打开会生成 `.obsidian/` 配置目录，勿手动修改。
3. **（可选）初始化 Git**：若需版本管理，在根目录执行 `git init`；`.gitignore` 已预设忽略 `users/` 与 `.kb/`（见 §9）。
4. **认识管家**：当前 Butler 后台进程未部署时，由 WorkBuddy 在对话中充当管家。直接对助手下达自然语言指令即可。

### 2.2 首次使用四步

**第 1 步：放东西（捕获）**
把一篇想收藏的文章、一条想法、一个文件，直接拖进 `resource/inbox/`（知识库本体）或 `users/inbox/`（个人事务）。**不要此刻就分类**，先让它在 inbox 待着。

**第 2 步：用模板建一篇正式笔记**
在 `knowledge/` 下新建笔记，插入 `templates/concept.md` 模板（或直接复制其内容）。模板头部是 YAML frontmatter：

```yaml
---
id: kb-2026-0001
type: concept
category: 人工智能
topic: []
tags: [ai]
status: inbox
source: web
related: []
created: 2026-08-26
updated: 2026-08-26
---
# 概念标题

## 定义
> 一句话说清它是什么。

## 要点
- 

## 关联
- 
```

**第 3 步：填元数据（对照合同）**

- `id`：唯一标识，建议 `kb-年-序号` 或 `res-年-序号`，**必填、不可重复**。
- `type`：必须是 `concept | topic | moc` 之一（knowledge 合同）。
- `category`：必须是 `人工智能 | 产品 | 读书 | 生活 | 其他` 之一，**必填**。
- `tags`：仅允许 `ai | rag | pkm | obsidian | product | reading`，超出会被标记。
- `status`：`inbox → draft → evergreen → archived` 的演进状态，**必填**，默认 `inbox`。

**第 4 步：让管家接管**
对 WorkBuddy 说："扫描 `resource/inbox`，把刚放的文件分类并抽取成知识笔记。" 管家会校验 frontmatter、给出分类建议、整理内容。**涉及删除或改写文件时，管家会先征求确认**（安全铁律，见 §3.4）。

### 2.3 基础使用方法

- **新建笔记**：优先用 `templates/` 下三套模板（concept / meeting / reading），保证 frontmatter 字段完整。
- **写双链**：正文中输入 `[[另一篇笔记标题]]`，Obsidian 会自动建立关联并在图谱中显示。
- **打标签**：frontmatter 的 `tags` 写数组，如 `tags: [ai, rag]`；注意 knowledge 合同的标签白名单。
- **状态推进**：随成熟度把 `status` 从 `inbox` 改到 `evergreen`（成熟常青笔记）。
- **查看仪表盘**：`Home.md` 汇总各目录与状态统计，可由管家刷新。
- **每日记录**：在 `daily/` 下按 `YYYY-MM-DD.md` 命名，沿用 `daily.schema.yaml`（必填 `date`，可选 `mood/tags/todos`）。

### 2.4 日常使用流程（CODE 方法）

推荐采用 **C-O-D-E** 循环组织日常：

1. **Capture（捕获）**：任何信息先丢进 `resource/inbox/` 或 `users/inbox/`，不分类、不犹豫。
2. **Organize（整理）**：定期让管家扫描 inbox，给出分类建议；使用者确认后将素材归入 `resource/{docs,media,data}` 或抽取进 `knowledge/`。
3. **Distill（精炼）**：为笔记补全 frontmatter、加 `[[wikilink]]`、推进 `status`，把资料提炼为可复用的知识卡片。
4. **Express（表达）**：通过 `Home.md` 仪表盘、`[[MOC 主题地图]]` 或检索，把知识重新输出为文章、决策、方案。

### 2.5 操作说明速查表

| 想做的事 | 操作位置 | 备注 |
|----------|----------|------|
| 收藏一篇文章 | 拖入 `resource/inbox/` | 延迟分类 |
| 记一条私人想法 | 写入 `users/inbox/` | 不进本体 |
| 写概念笔记 | `knowledge/concepts/`，用 `concept` 模板 | 必填 id/type/category/status |
| 写会议记录 | `knowledge/topics/`，用 `meeting` 模板 | 默认 status: draft |
| 写读书笔记 | `knowledge/topics/`，用 `reading` 模板 | 默认 category: 读书 |
| 记每日日志 | `daily/YYYY-MM-DD.md` | 必填 date |
| 存图片 / 媒体 | `assets/<year>/` | 配 `asset.schema.yaml` |
| 看全局概览 | 打开 `Home.md` | 管家可刷新 |

---

## 3. 与 WorkBuddy 联动使用

本章说明如何将知识库与 WorkBuddy 关联、配置并协同工作。

### 3.1 关联方式

- **工作区绑定**：知识库根目录 `<VAULT_ROOT>` 即 WorkBuddy 的工作区。助手在对话中对该目录的读写为"内部操作"（可大胆执行），对外部接口 / 账号 / 上传为"外部操作"（需先问）。
- **角色映射**：WorkBuddy 即管家（Butler）。任何管家能力（扫描 / 索引 / 分类 / 归档 / 清理 / 同步 / 生成首页）都通过对话指令触发。
- **无需部署进程**：不依赖常驻后台。每次开口，助手即时读取源文件、按 `schema/` 与 `.kb/config.yaml` 执行，再回写结果。

### 3.2 配置

管家行为由 `.kb/config.yaml` 定义，**热更新**（修改后无需重启即生效）。关键配置项：

| 配置项 | 典型值 | 含义 |
|--------|--------|------|
| `butler.watch_dirs` | `resource, knowledge, daily, assets` | 纳入管理的目录（**已移除 `users`**） |
| `butler.ignore` | `.obsidian, .kb, archive, users` | 不扫描 / 索引 / 分类 / 清理的目录 |
| `scan.mode` | `incremental` | 增量扫描（另有 `full`） |
| `scan.interval_minutes` | `15` | 兜底定时扫描间隔 |
| `index.backend` | `sqlite` | 全文索引后端（可插拔 meilisearch） |
| `index.semantic` | `false` | 语义检索（需 embedding 后端，默认关） |
| `classify.auto_apply` | `false` | **只建议，不自动改 frontmatter** |
| `cleanup.dedupe / orphan` | `true` | 内容哈希去重、孤儿资源检测 |
| `cleanup.stale_days` | `180` | 过期阈值（天） |
| `cleanup.dry_run_default` | `true` | 清理默认先预览、不真删 |
| `dashboard.auto_generate` | `true` | 自动刷新 `Home.md` |
| `sync.external_hooks` | `true` | 监听 Obsidian Sync / git 完成事件后重载 |

> 修改配置：直接编辑 `.kb/config.yaml`，保存后管家下次执行即采用新规则。

### 3.3 协同工作流

| 工作流 | 触发指令示例 | 管家行为 | 注意事项 |
|--------|--------------|----------|----------|
| 摄入（Ingest） | "把 `resource/inbox` 里的文件分类" | 读取文件 → 对照 schema 校验 → 给出分类建议 → 抽取要点写入 `knowledge/` | 不改写原始 inbox 文件，除非确认 |
| 检索（Search） | "找所有 `status: evergreen` 且 `tags: ai` 的笔记" | 读取索引或全量扫描 frontmatter，返回结果 | 索引未部署时退化为全量文件扫描，仍准确 |
| 分类（Classify） | "检查一下 `knowledge/` 的元数据是否规范" | 逐篇比对 schema，列出缺失 / 越界字段 | `auto_apply: false`，只报告不自动改 |
| 归档（Archive） | "把过期的 inbox 资源归档" | 按 `stale_days` 与 `status` 筛选，`dry_run` 预览清单 | **默认预览不删**，确认后才移动 |
| 清理（Cleanup） | "检测未被引用的资源" | 扫描 `assets/` 与 `[[wikilink]]`，报告孤儿 | 删除动作必须使用者明确同意 |
| 同步（Sync） | "Obsidian Sync / git 提交后重载索引" | 监听完成事件后重建索引 | 当前无运行进程时，下次对话自动基于最新文件 |
| 仪表盘（Dashboard） | "刷新首页" | 统计各目录 / 状态，重写 `Home.md` | 手动改过 `Home.md` 会被覆盖，重要改动先备份 |

### 3.4 指令范式与权限边界

- **有效指令结构**：`动作 + 目标范围 + 期望产出`。例："扫描 `resource/inbox`，把 PDF 抽成 concept 笔记，列出待我确认的元数据。"
- **安全铁律（务必遵守）**：
  - 密码、密钥、API key、token **绝不写进代码或文件**。
  - 以下行为**必须先征求使用者同意**：删除或批量删除文件、修改外部接口、操作真实账号、上传数据。
  - 日志不输出隐私信息。
- **模糊 / 矛盾指令**：管家会停下来询问，不会自行猜测或硬执行。
- **能力边界**：超出助手能力的事，会直接说明并给出替代方案。

### 3.5 users 独立单元的特殊联动

- `users/` **不进入**任何管家工作流（已在 `watch_dirs` 移除并加入 `ignore`）。
- 若需让知识库本体与 `users/` 交互（如把 `users/projects/` 的内容引用进知识库），**必须发出明确的交叉指令**，例如："把 `users/projects/xxx` 的摘要作为一篇 knowledge 笔记写入本体。" 否则两边互不触碰。
- `users/` 自带 `users/schema/user.schema.yaml`，字段体系（`kind/category/status` 等）与本体独立，互不影响。

---

## 4. 常见绊脚点与误区

本章列举使用者在实际操作中容易卡住的位置、典型误区与可能产生的错误。对应解决方案见 §5。

### 4.1 结构类

- **P-01 误以为"新建文件夹就自动被管理"**：在 `resource/`、`knowledge/` 下随手建子目录，以为管家会自动识别。实际上新目录要纳入管理，需在 `schema/` 增加对应 `xxx.schema.yaml` 合同，否则管家按既定四份合同行事，新目录内容可能不被正确归类。
- **P-02 深嵌套目录树**：试图用 `knowledge/AI/算法/排序/快速排序.md` 多层树组织，违背"用 tag + wikilink + 浅目录"的设计，导致检索与关联困难。
- **P-03 把个人事务混进本体**：把本该放 `users/` 的项目 / 日记写进了 `knowledge/` 或 `daily/`，污染知识库本体，日后启用隔离时难以拆分。
- **P-04 误以为 users 也会被扫描**：在 `users/` 放了内容，却期待管家帮忙分类、刷新首页——实际 `users/` 被 `ignore` 排除。

### 4.2 元数据类

- **P-05 必填字段缺失**：`resource/knowledge` 的 `id`、`type`、`status` 为必填，漏填会导致校验失败、索引异常。
- **P-06 枚举值写错**：`status` 写成 `processing`（正确为 `processed`）、`type` 写成 `note`（knowledge 正确为 `concept/topic/moc`），造成合同校验不通过。
- **P-07 标签越界**：knowledge 的 `tags` 仅允许 `ai/rag/pkm/obsidian/product/reading`，写了白名单外的标签会被标记越界。
- **P-08 id 重复**：复制模板后忘记改 `id`，两篇笔记 `id` 相同，检索与关联混淆。
- **P-09 日期格式或类型错误**：`created/updated/added/date` 应为合法日期（如 `2026-08-26`），写成 `今天` 或 `08/26` 会被类型校验拒收。

### 4.3 工具与联动类

- **P-10 误以为索引已实时存在**：当前 Butler 进程未部署时，所谓"全文索引"在对话触达前并不存在；首次检索退化为全量文件扫描，速度随库规模下降。
- **P-11 清理"看似执行实未执行"**：`cleanup.dry_run_default: true`，管家默认只给预览清单、不真删。使用者误以为已清理，实则文件仍在。
- **P-12 Home.md 被覆盖**：手动改了 `Home.md` 后让管家"刷新首页"，改动被覆盖。
- **P-13 隐私写入文件**：把密钥、token 误写进笔记或 `.kb/` 日志，违反安全铁律。
- **P-14 删除 / 批量操作未确认**：期待助手直接删文件，但安全铁律要求先问，导致操作"没反应"，误以为失灵。

### 4.4 隔离与边界类

- **P-15 误将 users 纳入 git / 图谱**：以为 `users/` 会随知识库一起提交或显示，实际已双重忽略；若日后需纳入版本管理，须显式调整 `.gitignore`。
- **P-16 交叉指令边界模糊**：让管家"参考 users 里的内容"，却未说清是"只读引用"还是"写入本体"，导致越界或遗漏。

### 4.5 Obsidian 协同类

- **P-17 图谱里找不到 users**：以为图谱漏了文件，实际 `.obsidianignore` 刻意排除 `users/`，属隔离设计而非故障。
- **P-18 frontmatter 被可视化编辑打乱**：在 Obsidian Properties 中误删 `---` 分隔或把字段写错类型，导致 YAML 解析失败、整篇笔记元数据丢失。
- **P-19 插件查询依赖管家索引**：装了 Dataview 却期待它读取"管家索引"；实际 Dataview 直接读文件 frontmatter，与管家索引是两套体系，互不替代。
- **P-20 同步后冲突未处理**：多端 Obsidian Sync / git 同时改同一文件，产生冲突标记（如 `=======` 分割块），未手动合并导致内容混乱。

---

## 5. 问题解决与规避

针对 §4 的问题，分别给出**解决方案**与**事前避免方法**。

| 编号 | 问题 | 解决方案 | 事前避免 |
|------|------|----------|----------|
| P-01 | 新建文件夹不被管理 | 在 `schema/` 新建 `xxx.schema.yaml` 定义字段，告知管家纳入 `watch_dirs` | 新增目录前先写合同，再放内容；不确定时先问管家 |
| P-02 | 深嵌套树难检索 | 扁平化目录，改用 `#tag` 与 `[[wikilink]]` 组织 | 遵循"浅目录 + 标签 + 双链"设计，不建超过两层的树 |
| P-03 | 个人事务污染本体 | 把内容迁移到 `users/`（明确交叉指令下） | 落笔前先判断归属：知识 → 本体，个人 → `users/` |
| P-04 | users 不被扫描 | 理解这是隔离设计；如需处理 `users/` 内容，单独下指令且明确范围 | 记牢 `users/` 是独立单元，不期待管家自动处理 |
| P-05 | 必填字段缺失 | 用模板建笔记，模板已含必填字段；让管家 `classify` 体检补齐 | 一律从 `templates/` 起手，不裸建空文件 |
| P-06 | 枚举值写错 | 对照 §1.4 / schema 修正；管家 `classify` 会列出越界项 | 写值时复制 schema 中的枚举原文，不自造词 |
| P-07 | 标签越界 | 删除越界标签或换成白名单内标签 | 仅使用 knowledge 白名单 `ai/rag/pkm/obsidian/product/reading` |
| P-08 | id 重复 | 重命名其中一篇的 `id` 为唯一值 | 建笔记第一件事就是改 `id`，用 `kb-年-序号` 规则 |
| P-09 | 日期格式错 | 改为 ISO 格式 `YYYY-MM-DD` | 用 Obsidian Properties 日期选择器，避免手输 |
| P-10 | 误以为索引实时 | 首次检索让管家全量扫描；或要求"建立索引" | 理解 Butler 未部署时索引是按需生成 |
| P-11 | 清理未执行 | 看管家 `dry_run` 预览清单，确认后说"执行" | 记住默认只预览；要真删必须明确"确认执行" |
| P-12 | Home 被覆盖 | 重要改动另存 `Home.custom.md` 或让管家在模板保留 | 不在 `Home.md` 写个人注释；需自定义先备份 |
| P-13 | 隐私入文件 | 立即从文件 / 日志移除敏感信息 | 遵守安全铁律，密钥只存专用密钥库 |
| P-14 | 删除无反应 | 收到询问时明确"同意删除" | 理解删除 / 批量 / 外部操作为何需确认，主动授权 |
| P-15 | users 未纳入 | 如需版本管理，编辑 `.gitignore` 移除 `users/` 行（谨慎） | 明确 `users/` 隔离意图；要纳入须显式调整 |
| P-16 | 交叉指令模糊 | 重下明确指令，写清"只读 / 写入 / 方向" | 涉及 `users↔本体` 时，用"把 X 的 Y 作为 Z 写入 W"句式 |
| P-17 | 图谱缺 users | 理解 `.obsidianignore` 刻意排除；如需浏览可移除该行 | 明确隔离意图，不误判为故障 |
| P-18 | frontmatter 乱 | 用 Properties 面板编辑，避免手改 `---`；出错用 YAML 校验修复 | 不手动粘贴破坏结构的文本 |
| P-19 | 插件读不到索引 | 理解 Dataview 读文件而非管家索引；建查询直接用 frontmatter | 区分两套体系，不混用预期 |
| P-20 | 同步冲突 | 手动合并冲突块，保留正确版本；必要时用 git 差异工具 | 单端编辑、保存后同步再开另一端的习惯 |

---

## 6. 知识库管理

本章说明日常维护、内容组织、更新与清理的规范。

### 6.1 日常维护

- **定期捕获**：养成"先丢 inbox，后分类"的习惯，降低记录阻力。
- **元数据体检**：每周让管家执行一次 `classify`（对照 schema 体检），及时修补缺失 / 越界字段。
- **状态推进**：笔记成熟后把 `status` 推到 `evergreen`；确认无用的推到 `archived`。
- **双链养护**：撰写时随手加 `[[wikilink]]`，让知识成网而非成堆。
- **首页刷新**：让管家按需刷新 `Home.md`，掌握全局概览。

### 6.2 内容组织规范

- **目录职责清晰**：资源进 `resource/`、知识进 `knowledge/`、日志进 `daily/`、附件进 `assets/`、归档进 `archive/`、个人进 `users/`。
- **标签克制**：标签用于跨域归类，不宜过多；knowledge 严格用白名单。
- **模板优先**：所有新笔记从 `templates/` 起手，保证结构一致、可被机器处理。
- **命名稳定**：文件名即标题；`id` 一旦设定不随意改，避免关联断裂。

### 6.3 更新与清理

- **去重**：开启 `cleanup.dedupe`（内容哈希），管家报告重复项后由使用者确认合并 / 删除。
- **孤儿检测**：`cleanup.orphan` 检测 `assets/` 中未被任何笔记引用的资源，定期回收。
- **过期清理**：`stale_days: 180`，超过阈值且在 `inbox` 未处理者纳入候选；**默认 `dry_run`，确认后才动**。
- **archive 策略**：完成的资源 / 笔记移入 `archive/`，保持本体轻量；管家 `ignore` 含 `archive`，不重复扫描。

### 6.4 版本化与巡检

- **版本化（可选）**：`git init` 后提交；`.gitignore` 已忽略 `users/` 与 `.kb/`（派生数据），提交的是纯知识源。
- **巡检周期**：
  - **每日**：捕获进 inbox，推进当日 `daily/`。
  - **每周**：管家 `classify` 体检 + 刷新 `Home.md`。
  - **每月**：`dedupe` + `orphan` 清理预览，确认后执行；复查 `users↔本体` 边界。
  - **每季**：审视 `schema/` 合同是否仍匹配需求，必要时增补。

---

## 7. 问题汇总报告

将 §4、§5 的潜在问题汇总为结构化综合报告，便于巡检与复盘。

### 7.1 问题分类统计

| 类别 | 问题数 | 编号 |
|------|--------|------|
| 结构类 | 4 | P-01 ~ P-04 |
| 元数据类 | 5 | P-05 ~ P-09 |
| 工具与联动类 | 5 | P-10 ~ P-14 |
| 隔离与边界类 | 2 | P-15 ~ P-16 |
| Obsidian 协同类 | 4 | P-17 ~ P-20 |
| **合计** | **20** | — |

### 7.2 综合问题清单（结构化）

| 编号 | 类别 | 困难位置 | 典型误区 | 可能错误 | 解决要点 | 事前规避 |
|------|------|----------|----------|----------|----------|----------|
| P-01 | 结构 | 新增子目录 | 建文件夹 = 被管理 | 内容不被归类 | 加 `schema` 合同 | 先合同后内容 |
| P-02 | 结构 | 深层目录 | 多层树好组织 | 检索 / 关联难 | 扁平化 + 标签 + 双链 | 不超两层树 |
| P-03 | 结构 | knowledge/daily | 个人事写进本体 | 本体污染难拆 | 迁移到 `users/` | 先判归属 |
| P-04 | 结构 | users/ | 期待被扫描 | 误以为失灵 | 理解隔离设计 | 记牢独立单元 |
| P-05 | 元数据 | frontmatter | 漏填必填项 | 校验 / 索引失败 | 用模板 + 体检补齐 | 一律从模板起手 |
| P-06 | 元数据 | status/type | 自造枚举词 | 合同不通过 | 对照 schema 修正 | 复制枚举原文 |
| P-07 | 元数据 | tags | 随意打标签 | 标签越界 | 换白名单标签 | 仅用白名单 |
| P-08 | 元数据 | id | 复制忘改 id | 检索关联混淆 | 改名唯一 id | 建笔记先改 id |
| P-09 | 元数据 | 日期字段 | 手输非 ISO | 类型拒收 | 改 `YYYY-MM-DD` | 用日期选择器 |
| P-10 | 联动 | 索引 | 以为实时索引 | 首次慢 / 空结果 | 全量扫描或建索引 | 理解按需生成 |
| P-11 | 联动 | 清理 | 默认即执行 | 误以为已删 | 看预览后确认执行 | 记住 dry-run |
| P-12 | 联动 | Home.md | 手动改会被覆盖 | 改动被覆盖 | 另存 / 模板保留 | 不写个人注释 |
| P-13 | 联动 | 文件 / 日志 | 密钥入文件 | 隐私泄露 | 立即移除 | 密钥库专用 |
| P-14 | 联动 | 删除操作 | 期待直接删 | 操作无反应 | 明确授权确认 | 理解需先问 |
| P-15 | 隔离 | git/图谱 | 以为一并纳入 | 实际被忽略 | 显式调 `.gitignore` | 明确隔离意图 |
| P-16 | 边界 | 交叉指令 | 指令含糊 | 越界或遗漏 | 重下明确指令 | 写清方向 / 动作 |
| P-17 | Obsidian | 图谱 | 以为漏文件 | 误判故障 | 理解 ignore 排除 | 明确隔离 |
| P-18 | Obsidian | frontmatter | 手改破坏结构 | YAML 解析失败 | Properties 修复 | 不手改 `---` |
| P-19 | Obsidian | 插件 | 期待读管家索引 | 查询为空 | 用 frontmatter 查询 | 区分两套体系 |
| P-20 | Obsidian | 同步 | 多端同改 | 冲突块混乱 | 手动合并冲突 | 单端编辑习惯 |

### 7.3 典型故障专题

#### 7.3.1 同步冲突
- **现象**：Obsidian Sync 或 git 多端并发编辑同一笔记，文件内出现 `<<<<<<<` / `=======` / `>>>>>>>` 冲突标记，或 `.md` 出现 `笔记名 (冲突副本).md`。
- **原因**：同一文件在两处被修改且未先拉取最新。
- **解决**：以一端的版本为准，手动合并差异；git 场景用 `git diff` / 合并工具；合并后删除冲突副本。
- **规避**：养成"先同步再编辑、编辑后即同步"的习惯；避免两设备同时长时间离线 editing 同一文件。

#### 7.3.2 插件配置
- **现象**：Dataview / Templater 查询无结果或模板插入失败。
- **原因**：插件未启用、查询语法基于"管家索引"而非 frontmatter、模板目录未指向 `templates/`、或 frontmatter 字段缺失导致查询条件不成立。
- **解决**：确认插件已启用；Dataview 查询直接基于 frontmatter 字段；Templater 模板目录指向 `templates/`；用管家 `classify` 先补齐字段。
- **规避**：插件查询只依赖 frontmatter；模板目录一次配好并记入本手册。

#### 7.3.3 格式错乱
- **现象**：笔记在 Obsidian 中预览异常、Properties 不显示、双链失效。
- **原因**：YAML frontmatter 的 `---` 缺失 / 多余、缩进用 Tab、字段值含未转义特殊字符、列表与标量混写。
- **解决**：用 Properties 面板重建 frontmatter；或用在线 YAML 校验修复缩进与引号；双链失效多为标题改名未同步 `[[wikilink]]`，批量替换即可。
- **规避**：始终用模板起手；YAML 用空格缩进；含冒号 / 引号的值加引号。

### 7.4 风险等级提示

- **高（数据不可逆）**：P-11、P-12、P-13、P-14、P-20 —— 涉及删除、覆盖、隐私、冲突，务必走确认 / 合并流程。
- **中（结构 / 关联受损）**：P-01、P-03、P-08、P-15、P-16 —— 影响组织清晰度与隔离性，需主动规范。
- **低（可自动修复）**：P-05、P-06、P-07、P-09、P-10、P-17、P-18、P-19 —— 多可被管家体检或 Properties 面板发现并修正。

---

## 8. 与 Obsidian 协同使用

Obsidian 是知识库的可视化与编辑前端。本章说明关联方式与日常工作流。

### 8.1 关联与打开

1. **打开 Vault**：Obsidian → "Open another vault" → 选择 `<VAULT_ROOT>`。首次打开生成 `.obsidian/`（已列入 `ignore`，管家不碰）。
2. **模板核心（Templater / Core Templates）**：若使用社区插件 Templater，可在设置中把模板目录指向 `templates/`，新建笔记时一键插入 `concept/meeting/reading` 模板，自动带出正确 frontmatter 骨架。
3. **属性面板（Properties）**：Obsidian 1.4+ 以 Properties 视图编辑 frontmatter，所见即 YAML，避免手写错位。
4. **图谱（Graph）**：默认图谱会展示 `resource/knowledge/daily/assets` 之间的 `[[wikilink]]` 关系。**`users/` 已被 `.obsidianignore` 排除**，不参与图谱——这是"隔离"的刻意结果，非配置失误。

### 8.2 忽略规则（隔离的视觉体现）

| 文件 | 规则 | 效果 |
|------|------|------|
| `.gitignore` | 含 `users/` | 知识库 git 提交不含 `users/` |
| `.obsidianignore` | 含 `users/` | Obsidian 不索引、`users/` 不进图谱 / 搜索 |

> 若希望 Obsidian 中仍能**浏览**（而非忽略）`users/` 文件夹，可删除 `.obsidianignore` 中的 `users/` 一行——这不影响逻辑隔离（管家仍不扫描），但会让 `users/` 出现在图谱中。是否如此，由使用者决定。

### 8.3 日常工作流

- **捕获即拖拽**：把网页 / 文件拖入 `resource/inbox/`；Obsidian 内可直接新建文件。
- **双链写作**：撰写时输入 `[[` 触发自动补全，建立知识网络；`[[MOC 主题地图]]` 可做索引页。
- **属性视图筛选**：用 Obsidian 的"属性"按 `status`、`tags`、`category` 分组，相当于轻量数据库视图。
- **Dataview 查询（若装插件）**：可基于 frontmatter 写查询，如列出所有 `status = evergreen` 的概念笔记——依赖文件本身，无需管家索引。
- **同步**：若开启 Obsidian Sync，管家可监听完成事件后重载索引（见 §3.2 `sync.external_hooks`）。

### 8.4 双向同步

- **同步机制**：Obsidian Sync（官方）或 git 均可在多端保持 `<VAULT_ROOT>` 一致。管家在收到"同步完成"事件后重载索引。
- **单向 vs 双向**：内容本身在文件中，是"双向"的——任一端修改都会同步到对端；管家对文件的索引是派生数据，可随时重建，不参与同步冲突。
- **最佳实践**：单端编辑 → 保存 → 同步 → 再开另一端；避免离线并发改同一文件（见 §7.3.1）。

### 8.5 笔记互链

- **建立链接**：正文中 `[[笔记标题]]` 即建立引用；跨目录同样有效。
- **反向链接**：Obsidian 自动显示"反向链接"面板，列出哪些笔记引用了当前笔记，是知识网络的关键。
- **关系图（MOC）**：用 `type: moc` 的笔记做主题地图，集中 `[[wikilink]]` 到相关概念 / 主题，作为入口页。
- **维护**：标题改名后，用全局替换更新旧 `[[wikilink]]`，保持链接有效。

### 8.6 格式兼容

- **frontmatter 兼容**：Obsidian Properties 与手写 YAML 等价；本框架 schema 字段均为 Obsidian 可识别的标量 / 列表 / 日期类型。
- **编码与换行**：统一 UTF-8、LF 换行，避免 Windows / 其他系统混用导致差异。
- **附件路径**：`assets/<year>/` 下的图片用相对路径 `![[assets/2026/xxx.png]]` 或 `![](assets/2026/xxx.png)` 嵌入，保证跨端可用。
- **插件无关性**：即使不装任何社区插件，纯 Obsidian 也能正常打开、编辑、双链本知识库；插件只增强体验。

---

> 本手册与 `<VAULT_ROOT>/README.md`、`schema/*.yaml`、`.kb/config.yaml` 互为补充：README 与 schema 为权威契约，本手册为使用说明。若三者出现冲突，以代码级契约（schema / config）为准，并反馈管家修订本手册。
> 如果遇到问题，可以联系个人邮箱：Lwq_Andrew@outlook.com，我会尽力协作。感谢您的使用与帮助。
