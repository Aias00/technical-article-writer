# Article Package Contract

## Canonical Files

### `raw.md`

Preserve readable source material, URLs, attribution, retrieval dates, and visible source
boundaries.

标明材料是摘录、转述、源码观察还是执行记录。已有正文的副本标记为历史稿，
引用来源仍需独立定位。复制正文到该文件不能补足来源证据。
提交哈希、检索日期、版本快照、目录与文件统计、完整验证日志存放在此文件或
meta.json。它们是研究记录，不是正文必填内容；无需例行复制到导语或文末。

### `content.md`

Normalize research into article-ready notes: verified facts, mechanisms, commands,
prerequisites, versions, configuration, limitations, failure modes, and interpretations.

在这些笔记之前写简短的写作约定，再按解释顺序整理素材。

- 目标读者、核心问题、现有证据支持的回答、读者读完后的所得。
- 文章类型及选择依据。新仓库默认项目介绍，在笔记中列出主要用途、功能、场景
  与使用结果的覆盖；专题记录用户指定的功能或问题。不要直接用源码目录作提纲。
- 各节要回答的问题、所用证据、与前后节的联系。
- 未采用的主要材料及原因，例如与标题问题关系弱、验证不足或适合另写。

保持条目简短，围绕解释需要整理。`content.md` 与 `article.md` 应体现从素材
筛选到成文的过程。三份正文完全相同时，先恢复有独立依据的素材记录和提纲，
并如实标明证据缺口。

### `meta.json`

Use this minimum schema:

```json
{
  "title": "Working article title",
  "slug": "article-slug",
  "language": "zh-CN",
  "articleType": "repository-overview|tutorial|project-analysis|news-analysis|case-study|opinion",
  "targetAudience": "practitioner",
  "targetPlatforms": ["tencent-dev-community"],
  "createdAt": "ISO-8601 timestamp",
  "updatedAt": "ISO-8601 timestamp",
  "sources": [
    {
      "url": "https://example.com",
      "title": "Source title",
      "publisher": "Publisher",
      "sourceType": "primary|secondary|discussion",
      "publishedAt": null,
      "retrievedAt": "ISO-8601 timestamp"
    }
  ],
  "review": {
    "status": "ready|needs-revision|blocked",
    "checkedAt": "ISO-8601 timestamp",
    "blockers": []
  }
}
```

Add useful fields without removing provenance fields.

新仓库介绍使用 `repository-overview`。旧稿已有的 `project-analysis` 可继续保留，
按实际内容核对类型，避免批量改写历史元数据。文章类型是写作约定，现有发布 CLI
沿用原有正文和标题参数。

保留现有 `review.findings`、`revisions`、`verification`、`publish` 等字段与用户
已有命名；旧版元数据可以增量补充。上方枚举文字是字段说明，实际保存一个有效值。

更新稿件时可在 `review` 下增量补充以下信息。

- `articleSha256` 记录审阅通过的 `article.md` 完整字节摘要。
- `titleReviewed` 记录当时的 H1，`assetsReviewed` 按需记录已核验图片的路径与摘要。
- `editorial` 简述主题、主线、清晰度、自然中文、素材取舍的复查结论。
- `issues` 记录实际发现的 `location`、`problem`、`action`、`status` 和复查依据。

已有字段可以表达相同信息时复用它们。摘要由文件计算。一个最小的更新记录可
采用以下结构，文字内容应替换为本稿实际发现。

```json
{
  "review": {
    "status": "needs-revision",
    "blockers": ["迁移兼容性主题中混入了独立的运行控制功能"],
    "issues": [
      {
        "location": "正文第四节",
        "problem": "该节没有说明与标题问题的联系",
        "action": "先移入素材记录，重排迁移检查的解释顺序",
        "status": "open"
      }
    ]
  }
}
```

主线与关键解释复查通过后，更新状态、时间和实际文件摘要。正文、标题或图片
发生变化时重新核对受影响部分。旧文章包缺少摘要时，读取当前稿件完成检查并
补记，避免仅凭旧的 `ready` 状态断言当前稿件通过。

### `article.md`

Keep exactly one H1 at the start. Treat this file as the source of truth. Use relative
paths for images under `images/`.

### `images/`

Store only images used by the article or publishing package. Use stable descriptive
filenames and preserve aspect ratio.

## Optional Derived Files

Platform formatters may add HTML, covers, cards, or alternate article variants.
Regenerate these from `article.md`.

## 发布交接（可选）

本技能不附带浏览器自动化、平台登录或上传脚本。写作、审阅和文章包交付可独立使用；
发布时调用使用者已安装且获授权的发布器，规则见 [发布偏好配置](publishing.md)。

交接时提供最终 article.md 的绝对路径、标题、可选封面及当前审阅记录。检查文件
存在，标题与 H1 一致，图片路径有效，正文只使用目标发布器支持的 Markdown。
标题由写作阶段确定，发布器不重复起题。核对实际平台的字数和封面要求。

腾讯云社区可配合单独安装的 tencent-dev-community-publisher。其脚本路径、
参数与标签要求以安装版本为准，不假设本机目录，也不把示例命令当作已执行。
正文来源保存在 raw.md 和 meta.sources，是否在正文展示引用按用户要求与内容需要
决定。仓库介绍无需为发布而强行跑完构建和测试，也不能把未执行的内容称为实测。

有发布授权时直接继续正式提交。--dry-run 是否联网、填写编辑器或上传图片取决于
发布器，先读其说明；试填通过不等于发布成功。保存实际平台回执，已发布记录保留
当时的标题与时间，不用修改元数据来冒充线上更新。
