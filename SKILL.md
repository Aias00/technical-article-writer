---
name: technical-article-writer
description: Research and write reviewed Chinese technical articles from topics, URLs, GitHub repositories, news or supplied material. For a new repository link, default to a clear project overview covering its purpose, practical capabilities, user workflows and outcomes. Use for drafting, revision, article packaging or an explicit publisher handoff.
allowed-tools: Read,Write,Edit,Glob,Grep,Bash,WebSearch,WebFetch
---

# Technical Article Writer

Produce a grounded, reviewed article package through one entry point. Keep research,
writing, review, and publishing as separate phases so source-specific retrieval does not
leak into platform-specific publishing logic.

## 发布模式与使用者偏好

本技能默认交付审阅后的文章包。用户当次要求发布，或已为指定平台与账号明确配置
自动发布偏好时，完成写作和审阅后直接调用相应发布器，不要求重复确认。
安装本技能本身不构成发布授权，也不会继承作者的私人账号或发布许可。

用户明确说“只写草稿”“只审阅”“先别发”时不发布。仅讨论标题、修改 skill
或修改既有文章，不触发新发布、重发或批量补发历史稿件。
自动发布偏好写在使用者自己的宿主指令或配置中，示例见
[发布偏好配置](references/publishing.md)。凭据由发布器管理，不写进技能或文章包。
正式流程按已授权范围完成提交；成功或审核中后保留真实回执，不重复提交。

## Modes

Infer the smallest mode that satisfies the request:

- `discover`: find and rank candidate topics; do not draft unless requested.
- `draft`: research, write, review, and deliver an article package; default without publishing authorization.
- `rewrite`: revise an existing article while preserving verified facts and user edits.
- `publish`: validate an existing package and hand it to an installed publisher.
- `end-to-end`: draft, review, revise, preflight, then publish when requested or covered by an explicit standing preference for the destination.

Use end-to-end mode when the request or the user’s configured standing preference includes publication. Review and revise before publishing.

按用户要求的交付粒度执行。仅要标题、导语、提纲、局部润色或审阅意见时，在
相应范围完成并反馈，写作约定可直接给出或保存在已有笔记中。完整文章包用于
整篇创作及用户要求的包交付。编辑原稿依照用户明确授权的范围执行。

## Workflow

### 1. Resolve intent and output

Determine the subject, audience, article type, target platform, and mode. Make
conservative assumptions when they do not materially change the result.

用户给出一个新的仓库链接并要求“读这个、写文章、介绍、发布”时，默认写直观的
项目整体介绍。文章只回答几件事：它解决什么实际问题，用户能用它做什么，
典型使用过程和结果是什么，怎样开始使用。“介绍仓库”默认指介绍项目的功能与
用途，不等于展示源码目录、提交记录和工程统计。只有用户明确要求特定功能、机制、源码路径、
故障或实操教程时，才按该专题收窄。仅收到仓库链接时可直接按此默认执行。

### 起标题：核心用途在先，吸引力围绕它展开

读过 README 的项目定位、主要能力和代表性用法后，在 content.md 写一句朴素的
定位：这个项目是什么，主要帮谁完成什么事。必要时再记一个与核心用途直接相关
的特点。这是内部写作依据，不是文章的占位标题。先确定主旨，再拟标题和正文。

标题只表达一个中心：项目的核心用途及其直接价值。具体场景、痛点、反差和轻度
UC 式语气可以增强表达，但不能改变中心。选择标题时按“准确抓住重点、读者能懂、
有吸引力”的顺序取舍；不优先寻找最猎奇的能力。次要功能、最新小改动、安装方式、
目录规模和支持来源数量，不能仅因醒目就取代项目定位。

核心对象或用途要在标题中清楚出现，不能靠“这个开源神器”“连 AI 都搬进电脑”
等泛化表达吊悬念，再让导语补救。项目名按辨识需要使用，不强制前置。标题可围绕
一个代表性用途吸引人，正文仍介绍整个仓库，不扩写成仅讲该细节的教程。

生成候选时始终保持同一句项目定位，只变化表达。自然陈述、场景或问句均可，
不默认套“还在……？连……也……”或“一句话搞定”，不叠加多个卖点，不把依赖
安装、配置或人工参与的能力写成无条件保证。语气应有趣、具体，不回退成统一的
“仓库全览/项目介绍”模板；目录 slug 与 repository-overview 也不是标题格式。

在起题时问自己：只看这句话，读者会以为这个项目主要做什么？答案若偏离定位，
就重写该候选，不让正文迁就标题。自行选定自然且准确的一题，无需用户确认。
正文或材料改变了中心时同步调整标题，正常起题仍在写作阶段完成。

先在 `content.md` 用简短中文写清写作约定，已有稿件则先从正文提取并检查。

- 读者是谁，已经知道什么，眼下想解决什么问题。
- 本文回答的一个核心问题，以及现有证据支持的回答。
- 读完后，读者能解释什么、做出什么判断或完成什么操作。
- 标题承诺的范围，哪些相邻话题留在研究笔记。

这些信息通常可由请求与材料确定。只有选题方向会明显改变交付时才集中询问。
项目介绍按实际问题、主要用途、使用场景与结果、上手方式选择内容和顺序。
例如从一次输入怎样得到用户想要的结果展开，节标题用功能或场景命名，避免沿
源码目录逐层讲解。不要求每篇都有固定章节，内容讲清即可自然结束。
不要把单个功能、一次提交
或一个测试案例写成整篇仓库介绍。专题文章再根据证据收束到具体问题。版本说明、
多方案比较或完整盘点按用户范围组织，标题和结构随内容变化，避免给彼此独立的
改动编造共同因果。

按现有证据选择文章角度。自行选定“实测”“教程”“接入 CI”等方向时，在
`content.md` 记下对应交付物并检查是否做得到。标题承诺具体平台接入时，正文
应包含该平台的最小配置与结果确认方法。资料不足时标明相应缺口，按用户指定
的文章类型调整承诺。仓库概述保留项目全貌，单个未验证能力按证据说明。

Use a user-provided directory when present. Otherwise write to `./content/<slug>/`.
Never write generated articles into this skill directory.

### 2. Route and capture sources

Read [references/source-routing.md](references/source-routing.md). Prefer official
repositories, documentation, release notes, papers, standards, and vendor announcements.
Use news coverage, Hacker News comments, and social posts as context unless they are the
primary object being analyzed.

Save evidence before drafting. Keep exact URLs and retrieval timestamps. Separate source
statements, observed facts, and interpretation.

围绕核心问题找证据。把完整命令输出、仓库规模、测试流水和旁支发现留在
`raw.md`，正文采用能帮助读者理解用途、操作或结果的材料。提交锚点、分支、
采集日期、package.json 版本、文件/代码行/测试数量、目录树默认只记在 raw.md
或 meta.json，不在导语、主体或结尾例行展示。一次最小验证足以支持
核心论断时结束研究；用户要求审计、评测或完整复现时再按其范围展开。

### 3. Create the standard package

Read [references/article-package.md](references/article-package.md). Maintain:

```text
<slug>/
├── raw.md
├── content.md
├── meta.json
├── article.md
└── images/
```

Treat `article.md` as the source of truth. Do not patch derived HTML while Markdown is
still changing.

### 4. Draft from evidence

Read [references/writing-review.md](references/writing-review.md). Choose structure from
the article type instead of forcing every article into the same template.

先列出每节要回答的问题、与前一节的关系和所用证据，再写正文。逐节检查能否
直接帮助读者回答核心问题。仓库概述保留代表性的主要能力及其关系，专题文章
移走与具体问题无关的材料。局部功能和代码示例用于解释项目的代表性特点，详略
服从文章类型，避免一个示例占据全篇而遗漏其他主要组成。
开篇直接说项目用途和能帮用户完成什么。研究过程、提交哈希、文件数量和验证
清单留在资料记录，不挪到文末继续展示。版本、路径、技术组件仅在会改变安装、
兼容性、使用方式或结果理解时出现，并紧邻说明具体影响。用户明确要求源码导读、
架构拆解、版本比较或故障复现时，再按主题展示相关细节。
语气和组织方式参考 [修改示例](references/editorial-examples.md)。

Select the qualities needed to deliver the article's promise:

- explain the subject, mechanism, practical effect, prerequisites, and limits;
- include a reproducible command, configuration, API example, or minimum workflow when
  the topic supports one;
- date time-sensitive values and qualify unverified claims;
- distinguish shipped behavior from roadmap claims;
- preserve the intended voice without copying source prose.

### 5. Review and revise

Review `article.md` before presenting it as ready. Audit technical claims, evidence,
title/body alignment, teaching sequence, commands, limitations, and language.

按主题与结构、事实与解释、自然中文、格式与交接的顺序处理。先解决跑题、材料
拼接和关键含义不清，再润色句子。审稿记录写实际问题、位置、改法和复查结果。
项目介绍的标准是直观：读者能说清它解决什么问题、能做什么、使用后得到什么。
正文按用途和场景展开；只有帮助完成具体操作的路径才进入操作说明。
删除对理解和使用没有影响的工程统计，不用“仓库里有哪些目录”充当主要内容。
不要用作者的研究过程、复杂的
机制推导或固定的“适合谁/验证范围”段落代替仓库内容本身。
星数、测试通过数量、禁词零命中和格式完整分别作为对应检查结果，`ready` 还需
标题承诺兑现、主线连贯、普通技术读者能读懂。修改完成后以不熟悉研究过程的读者
身份重新通读，确认每个代词、术语和段落转折都有可见依据。

发布前先检查文章类型与请求是否一致。仓库概述应让首次接触项目的读者说清
项目定位、主要能力、典型使用过程、结果、上手入口和相关限制。教程再检查
关键操作与结果是否交付，专题再检查核心机制是否讲透。将检查对应到具体段落，
依照原请求补足缺口。独立审阅同样先核对请求覆盖，再评估事实与表达。

Unless the user explicitly requests review-only:

1. record material findings in an existing package's `meta.json` under `review`, or in the requested review output;
2. apply supported corrections to the requested draft or passage;
3. re-read the revised article;
4. run the language review in `references/writing-review.md`, checking matches in context;
5. continue to publication when authorized; otherwise return the revised article package.

Never invent a citation, benchmark, API, version, or repository behavior.

### 6. Preflight

Before declaring the package ready:

- confirm every local Markdown image exists;
- confirm code fences are closed and use explicit languages;
- confirm one H1 matches the intended title, and that the intended title matches the
  platform's length limit;
- confirm the body only uses Markdown the target platform's converter supports
  (check its documented support matrix before relying on tables, ordered lists, or
  inline code);
- confirm commands and configuration keys are traceable;
- confirm `meta.json` is valid JSON and lists material sources;
- confirm no unresolved placeholder or review blocker remains.

When the article needs a cover, use an appropriate image or an HTML-rendered title card.
Render Chinese lettering with a reliable font layer and visually check the result.

Read the platform handoff rules in `references/article-package.md` when publishing.

### 7. Hand off to a publisher when authorized

Honor the publishing mode above. When publication is already authorized, execute it without
asking for redundant confirmation. Keep platform authentication, upload, tagging, submission,
retry and success detection in the installed publisher; this skill does not implement them.

Tencent Developer Community may use a separately installed `tencent-dev-community-publisher`.
Other platforms use their own installed integration. Discover the actual skill path and tool
capabilities instead of assuming a local layout. See [publishing preferences](references/publishing.md).

If the requested publisher is unavailable, deliver the ready article package and explain the
missing integration. Do not silently choose another platform or claim publication succeeded.

## Completion Report

Report the article's main conclusion, package path, material revisions and unresolved
issues concisely. Add source/verification details when they affect trust, and the
publication status and ID/URL when applicable. Keep internal checklist text in metadata.
