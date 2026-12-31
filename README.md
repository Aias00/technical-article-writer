# Technical Article Writer

给一个 GitHub 仓库或主题，写出一篇重点清楚、读起来顺的中文技术文章。

标题先抓住项目的核心用途，再写得吸引人；正文直观介绍项目，不把小功能硬写成
整篇专题，也不把研究笔记直接拼成文章。

## 能做什么

- **仓库介绍**：讲清项目解决什么问题、主要功能、使用过程与结果，以及怎样上手。
- **标题生成**：按“核心用途准确 → 读者看得懂 → 表达有吸引力”起题，不固定套全览、反问或夸张模板。
- **自然中文**：减少术语堆叠、硬凑转折、长句和模板化结尾。
- **审阅修改**：检查主线、事实范围与标题承诺，按需要直接改稿。
- **文章包交付**：正文、素材记录、提纲、元数据和图片各归其位。
- **可选发布**：对接另行安装的发布器；支持使用者明确配置自动发布偏好。

这是给支持 SKILL.md 的 AI 宿主使用的指令包，不是独立文章生成程序。
实际检索、文件编辑和发布由宿主及其可用工具执行，无须为技能本身安装 Python 或 Node 依赖。

## 安装

先下载仓库：

```bash
git clone https://github.com/Aias00/technical-article-writer.git
```

选择你的宿主，将 **SKILL.md、references/、agents/** 放在同一个技能目录中。
例如首次安装到 Codex：

```bash
mkdir -p "$HOME/.codex/skills/technical-article-writer"
cp -R technical-article-writer/SKILL.md technical-article-writer/references \
  technical-article-writer/agents "$HOME/.codex/skills/technical-article-writer/"
```

Claude Code 可将目标目录换为 `~/.claude/skills/technical-article-writer/`，
WorkBuddy 可换为 `~/.workbuddy/skills/technical-article-writer/`。
已有同名技能时先备份自己的文件和偏好，再合并更新。按宿主方式刷新技能或开启新会话。
宿主需要具备读取公开资料与写入本地文章文件的能力；不同客户端行为以实际版本为准。

## 怎么用

```text
用 technical-article-writer 读这个仓库，写一篇直观的中文项目介绍：<仓库链接>
```

也可以这样指定范围：

- “读这个仓库，写好后交付文章包，先别发布。”
- “标题抓核心用途，写得吸引人；正文介绍整个项目。”
- “审阅这篇文章，重点改生硬表达和重复结尾。”
- “只给三个标题，不改正文。”
- “写好并发布到腾讯云社区。”（需另行安装和配置发布器）

仓库介绍不要求完整实测；资料和源码核对、实际运行与作者声明应区分清楚。
来源可保存在素材记录里，不强制正文堆引用，也不编造验证结果。

## 标题示例

| 项目主旨 | 标题表达示例 |
| --- | --- |
| 按兴趣筛选资讯，生成每日简报 | 信息太多看不过来？Horizon 帮你整理成一份每日简报 |
| 本地优先的 AI 会议笔记 | 开会不想上传录音？这个开源工具能在本地记笔记 |
| 用 Python 编写 GPU 计算 | 用 Python 写 GPU 计算：认识 NVIDIA 的 Warp 框架 |

例子只演示表达方式，实际写作须核对项目能力。不要为追求点击换掉文章重点。

## 产物

```text
content/<slug>/
├── article.md       # 正文
├── raw.md           # 素材与来源
├── content.md       # 项目定位、写作约定和提纲
├── meta.json        # 元数据、审阅与验证记录
└── images/         # 按需生成
```

## 自动发布

公开版不继承任何人的账号与发布授权。可在自己的宿主配置中明确指定默认发布平台、
账号和任务范围；之后正常新文章任务可直接写完、审阅、发布，不再二次确认。
“只审阅”“先别发”等当次指令优先。详见 [发布偏好配置](references/publishing.md)。

本仓库不捆绑腾讯云社区或其他平台发布脚本；缺少发布器时仍能完整交付文章包。
安装此公开版不会替你修改平台账号、获取登录态或触发旧文章重发。

## 文件结构

- [SKILL.md](SKILL.md)：入口、起题、写作、审阅与发布交接。
- [写作与审阅](references/writing-review.md)：读者视角、自然中文与主线控制。
- [表达示例](references/editorial-examples.md)：常见问题及修改方式。
- [来源处理](references/source-routing.md)：根据仓库、网页或用户资料选择证据。
- [文章包约定](references/article-package.md)：各文件职责与交接记录。
- [发布偏好](references/publishing.md)：使用者自行配置发布范围。
- `agents/openai.yaml`：支持该元数据的宿主展示信息。

## 版本与许可

当前版本 v1.0.1（变更见 [CHANGELOG](CHANGELOG.md)），从维护者的本地文章写作 skill 整理为独立公开版。仅包含通用指令、
参考文档和宿主展示信息，不包含私人文章、会话记录、个人配置或发布器登录数据。

采用 [Apache-2.0](LICENSE)。上游项目的代码、文档和第三方素材仍适用各自的许可。
