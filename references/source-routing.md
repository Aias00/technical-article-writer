# Source Routing

Select one primary route from the input. Add corroborating sources only when they
materially improve correctness.

## GitHub repository or Trending item

Read the README, relevant docs, release notes, package metadata, license, and the
implementation files needed to support technical claims.

对新仓库链接的默认介绍，先从 README、使用文档和代表性示例了解项目解决的
问题、主要功能、实际输入输出与使用入口。仅在核实某项能力所需时深入实现，
不为凑文章篇幅统计文件、代码行、目录层级或测试数量。

来源 URL、检索日期、提交锚点和版本范围保存在 raw.md 或 meta.json，供追溯使用，
不要直接变成导语和结尾。源码阅读是取证方式，正文结构按读者使用项目的过程
组织。用户明确要求源码导读、架构拆解或版本比较时，按对应主题扩大研究范围。

- Treat roadmap items as plans until code or releases confirm them.
- Do not infer maturity from popularity metrics.
- Do not lead with star counts. Include them only for requested popularity analysis and
  attach a retrieval date.
- Prefer one verified install or first-run path over a list of alternatives.

## Hacker News

Capture both the linked primary source and the discussion thread.

- Use the linked source as evidence for product or technical behavior.
- Treat comments as attributed opinions or examples of community reaction.
- Do not convert comment consensus into a measured fact.

## Twitter/X thread

Capture the complete public thread in order, plus primary links referenced by it.

- Preserve attribution for direct claims and quotations.
- Verify product, benchmark, release, and API claims against upstream material.
- State when the article analyzes public discussion rather than established fact.

## Tech-news article

Applies to TechCrunch, The Verge, Engadget, Fast Company, and similar publications.

- Save the readable article.
- Follow links to announcements, docs, papers, filings, or repositories for technical
  claims.
- Keep reporting, company claims, and interpretation distinct.
- Synthesize around the topic instead of rewriting paragraph by paragraph.

## Generic URL

Identify whether the page is primary documentation, a product page, an opinion article,
or an aggregator. Follow the closest primary source before drafting technical claims.

## Topic without a URL

Search official/upstream material first. Use reputable secondary coverage for context or
competing interpretation. Stop when the central claims, mechanism, practical path, and
limits are supported.

## User-supplied material

Treat supplied files and text as the primary scope. Retrieve external sources only when
asked or when a time-sensitive technical claim cannot be evaluated without them.
Preserve user edits and mark unresolved evidence gaps.

## Retrieval and environment limits

- Use the current environment's configured package sources and approved tools. Do not assume
  a particular workstation, mirror, proxy or installed publisher.
- When documentation moves, look for versioned docs or migration guides in the repository.
- Stop retrieval once there is enough evidence for the article's central claims. A repository
  introduction does not require a full build or benchmark; retain the limits of the evidence.

## Capture Format

Write `raw.md` as a source ledger:

```markdown
# Source title

- URL:
- Publisher/owner:
- Published:
- Retrieved:
- Source type: primary | secondary | discussion

## Relevant material

<captured text, notes, or excerpts>
```

Repeat the block for each source. Record inaccessible sources and limitations in
`meta.json`.

## 从素材到正文

围绕 `content.md` 中的读者问题筛选来源。为采用的核心论断留下可定位的原文、
文件或实测记录，再用自己的解释串起机制。仅附标题和链接不足以支持技术论断。

同一仓库中的多个功能按实际关系组织。只有说明了输入、处理、输出、共同约束或
比较维度，才将它们放在同一段解释中。整理后暂时用不上的素材保留在 `raw.md`。
保留原文的时间、条件与限制；跨版本拼接资料时逐项说明适用版本。

已有稿件缺少素材记录时，先标明哪些结论只有正文自述、哪些有独立依据，再补足
影响标题承诺的证据。新记录写明来源恢复的时间。正文复制件只能标作历史稿，
来源证据应另行定位。
