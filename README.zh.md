# anti-vibe-writing

![anti-vibe-writing：黑白漫画风 banner，四格讲述 AI 写作如何从满屏破折号、emoji 被平台删帖，到人工去味、最终"倍地道"过审](./anti-vibe-writing-banner-cn.png)

[![English](https://img.shields.io/badge/README-English-1f6feb?style=flat-square)](./README.md)
[![中文](https://img.shields.io/badge/README-%E4%B8%AD%E6%96%87-15803d?style=flat-square)](./README.zh.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-111111?style=flat-square)](./LICENSE)
[![Skill version](https://img.shields.io/badge/skill-1.10.0-orange?style=flat-square)](./CHANGELOG.md)

> This README comes in two languages: **[English](./README.md)** (the default) and **中文** (this page). Use the badges above to switch.

> **目标只有一个：让 AI 说话，倍儿地道。**

一个用于去除文档"AI 生成感"的 agent 写作技能。同时支持中英文，并提供可选模式用于贴合特定作者的语言风格。

![改写前后对比：一条 136 字的 AI 中文推文，带 emoji 开场、套路化开头、营销腔、破折号和 emoji 序号列表，改写成 78 字："AI 写的中文语法上挑不出毛病，可只要赋能、打通、不仅……而且、首先其次最后这几个词一冒头，读的人马上就知道是机器写的。"](./anti-vibe-writing-before-after-cn.png)

<sub>真实示例，出自 [`examples/07-tweet-zh.md`](./examples/07-tweet-zh.md)。更多见 [examples/](./examples/)。</sub>

它最适合放在初稿之后做最终润色。Claude Code、Codex 等任何基于大模型的 agent 起完稿之后，由它收尾。它做的是在不改原意的前提下，去掉那些明显的生成式痕迹：模板措辞、空泛抽象、咨询腔、过重的 Markdown 结构、过度分层的大纲、直接从对话或联网模型粘出来时残留的机器标记（`oaicite` / `turn0search0` / `[cite: 1]` / 【】角标之类），以及那种"什么都讲一点、什么都不下判断"的伪平衡。

如果默认的"干净模式"还不够，skill 还提供：
- **人味儿质感模式**：在合适的位置注入倒装、语气词、残句、非标准标点等真人写作痕迹（可选）
- **学习模式**：基于用户提供的真实样本提取一份可复用的 host profile，让后续稿子像"那个人写的"
- **场景预设**：针对推特 / 微博 / Reddit / 博客 / 播客 / 专业报告六个场景的具体约束

## 快速上手

本质上它就是一套 markdown 规则（`SKILL.md` + `references/` + `assets/`），不绑定任何一个 agent。Claude Code、Codex、Kimi、work-buddy、Hermes 之类，只要能读文件、或能接受一段指令，就能用。

**Claude Code 一步装好：**

```text
/plugin install anti-vibe-writing --marketplace weijt606/anti-vibe-writing
```

装好后用 `/anti-vibe-writing` 调用，或者直接让 Claude 帮你去 AI 味。Claude Code 低于 2.1.275 的话，先跑 `/plugin marketplace add weijt606/anti-vibe-writing`，再跑 `/plugin install anti-vibe-writing@anti-vibe-writing`。

**Codex、Cursor、Gemini CLI 等其他 agent，用 GitHub CLI 一步装好**（需要 gh 2.90 或更新）：

```bash
gh skill install weijt606/anti-vibe-writing anti-vibe-writing --agent codex --scope user
```

把 `codex` 换成 `cursor`、`gemini-cli`、`claude-code`、`opencode`，或 `gh skill install --help` 里列出的其他名字就行。装的是最新发布的版本，以后用 `gh skill update` 更新。没装 GitHub CLI 的话，照下面三步来。

**1. 拿到规则**

clone 本仓库，或只复制 `skills/anti-vibe-writing/` 这个目录：

```bash
git clone https://github.com/weijt606/anti-vibe-writing.git
```

**2. 喂给你的 agent（挑一种顺手的）**

- **最简单：直接把仓库链接丢给它**。不用先 clone，把 `https://github.com/weijt606/anti-vibe-writing` 发给 agent，让它自己读 `SKILL.md` 和 `references/`，照着配置、改写。能联网或能跑 git 的 agent 基本都行。
- **临时用一次（任何 agent 都行）**：打开 `skills/anti-vibe-writing/assets/rewrite-prompt-template.md`，里面有现成的指令块：英文的 Full Rewrite / Light Cleanup，和中文的「中文改写（带负向约束）」。复制对应语言那一段，连同草稿一起发给 agent。
- **让它长期照这套规则走**：把 `SKILL.md` 和对应语言的 `references/*patterns-to-remove.md` 放进你的 agent 加载上下文的地方。各家叫法不同：
  - 有 skills 目录的（如 Claude Code）：放到 `~/.claude/skills/anti-vibe-writing/`，之后用 `/anti-vibe-writing` 调用
  - 有项目指令文件的（如 Codex 的 `AGENTS.md`）：把规则写进去或 include 进去
  - 其他：贴进 system prompt / 自定义指令 / 知识库

**3.（可选）说清场景和模式**

一句话给够上下文，结果差很多：
- 场景：「这是一条推特 / 一篇公众号 / 一份技术备忘」
- 放松：「放松一点 / 博客风 / 像本人写的」→ 启用人味儿质感模式
- 学风格：贴几段你自己写的，说「学我的风格」→ 启用学习模式

拿不准就先什么都不说，默认的"干净模式"对大多数稿子都够用。

## 快速示例

外部读者扫一眼就能看到的前后对照在 [examples/](./examples/) 目录下。完整的回归基准仍放在 `references/` 里。

## 三种声音模式

| 模式 | 适用场景 | 触发方式 |
|---|---|---|
| 默认（干净） | 大部分产品、文档、专业稿件 | 默认行为，无需声明 |
| 人味儿质感 | 个人博客、创始人笔记、社交媒体 | "放松一点 / 博客风 / 像本人写的" |
| 学习模式 | 系列内容、个人 newsletter、声音一致的对外沟通 | 用户提供样本，或说"学我的风格" |

模式可与场景预设（推特 / 微博 / Reddit / 博客 / 播客 / 报告）叠加。冲突时的优先级在 `SKILL.md` 里写明。

人味儿质感模式下还有一个**社交专用的「随手打」子档**（默认关，需明确要求才开，说"开随手打"或"像手机随手发的"都行，按意图识别，不认死某句话；只说"放松一点"不会触发）：只在推特 / 微博等休闲场景加极少量随手感，比如漏句末标点、不大写、漏个虚词，**绝不碰数字、名称、链接**，也不做会改义的错别字。它是手机口语手感，不是"制造错误骗检测"。

## 适用场景

**最典型的一个场景：中文推特（X）。** 中文里的 AI 味在 X 上最容易露馅："赋能、打通""首先其次"、三连排比、机翻句式，一眼就能看出是 AI 写的。这个 skill 就是专门冲着这种"明显是机器写的"中文短贴去的，把它改回像真人随手发的那种。前后对照见 [`examples/07-tweet-zh.md`](./examples/07-tweet-zh.md) 和 [`examples/08-translationese-zh.md`](./examples/08-translationese-zh.md)。

用一句话说清场景（"这是一条 Reddit 评论"），对应的预设就会定下成稿的形态。每个预设的完整约束见 [`references/scenario-presets.md`](./skills/anti-vibe-writing/references/scenario-presets.md)。

| 场景 | 预设会怎么改 |
|---|---|
| X / 推特发帖、串帖 | 第一句钩住人，不用 markdown 列表，串帖每条能单独读，用具体数字代替"很多"。示例：[`03-tweet.md`](./examples/03-tweet.md)、[`07-tweet-zh.md`](./examples/07-tweet-zh.md) |
| 微博、即刻、小红书 | 段落短、多换行，适合手机屏读；emoji 和话题标签按平台习惯；不用"导语 + 一二三四 + 总结"那套。示例：[`04-weibo.md`](./examples/04-weibo.md) |
| Reddit、英文论坛评论 | 读着像真心帮忙：给一个具体细节，不用破折号，最多一个链接，有利益关系主动披露，遵守子版块对 AI 内容的规定 |
| 博客、公众号、Newsletter | 论点早出现，每个小标题都带信息，结尾落到读者能拿走什么 |
| 播客 show notes、视频脚本 | 按说话的节奏写，时间戳只标值得跳过去的地方，嘉宾原话照引，不堆头衔 |
| 专业报告、技术备忘、内部文档 | 结论明确，不确定性量化，写清取舍，不用 emoji。示例：[`06-technical-memo.md`](./examples/06-technical-memo.md) |

不说场景时，默认的干净模式也适用于 README 清理（[`02-readme-zh.md`](./examples/02-readme-zh.md)）、产品文档、落地页文案、提案和创始人笔记（[`05-founder-note.md`](./examples/05-founder-note.md)）。

另外几种用法：

- **先诊断再改。** 问一句"这段哪里有 AI 味"，会先列出主要的 AI 味来源和几处代表性改法，再决定要不要整篇改。诊断看的是多个特征同时出现，只有一两个破折号或者语法太完美，不会被判成 AI 写的。
- **轻度清理。** 大纲已经没问题时，说"结构别动，只改措辞"。在其他 agent 里，用 [`assets/rewrite-prompt-template.md`](./skills/anti-vibe-writing/assets/rewrite-prompt-template.md) 里的 Light Cleanup 指令块效果一样。
- **系列内容保持同一个声音。** 给几篇你自己写的，学习模式会建一份 host profile，公众号连载或创始人周报就能一直像你写的。

不适合的情况：从零写初稿；编数据、例子或证据；删掉 AI 生成声明；冒用未授权的真实人物口吻；拿来躲 AI 检测。这个 skill 只改文字读起来的感觉，不改内容本身。

## 目标输出

- 更像人写的节奏
- 更有意图的结构
- 更干净的措辞
- 更明确的声音
- 更少的"AI 味"
- 读起来像有人选过每一个字

## 仓库结构

```text
.claude-plugin/
  plugin.json                              # Claude Code 插件清单
  marketplace.json                         # 让 `/plugin install` 找得到
agents/
  README.md
  anti-vibe-writing-dev.agent.md           # 本地，不进 git
  anti-vibe-writing-dev.agent.example.md
skills/
  anti-vibe-writing/
    SKILL.md
    references/
      patterns-to-remove.md                # 英文 AI 味
      chinese-patterns-to-remove.md        # 中文 AI 味
      before-after-benchmarks.md           # 英文基准
      chinese-before-after.md              # 中文基准
      common-problems-and-fixes.md
      human-passes.md
      human-texture.md                     # 可选不规范
      learning-mode.md                     # 样本驱动的风格学习
      scenario-presets.md                  # 分场景约束
    assets/
      final-pass-checklist.md
      rewrite-prompt-template.md
      host-profile-template.md             # 可填的 host profile
      style-extraction-prompt.md           # 一次性提取提示词
examples/
  ...
scripts/
  check-own-prose.sh                       # CI：项目自己的文字也得过自己的规则
CHANGELOG.md
CONTRIBUTING.md
README.md                                    # 英文（默认）
README.zh.md                                 # 中文
LICENSE
```

## 文件使用说明

技能文件会进入版本控制。开发用 agent 文件默认为本地文件，并通过 Git 忽略，方便每个贡献者单独调整而不污染公开仓库。

如果你要创建本地 agent 文件，可以将 `agents/anti-vibe-writing-dev.agent.example.md` 复制为 `agents/anti-vibe-writing-dev.agent.md`。

如果你需要某个具体 agent 平台自动发现这些文件，仍然可能需要把它们同步到该平台要求的位置。

## 参考与致谢

这个 skill 借鉴了几个开源的 de-AI / humanizer 项目和文章。下面这些 pattern 是研究后改写进本项目自己的结构里的，原始分析和措辞归原作者所有。感谢：

英文：
- [blader/humanizer](https://github.com/blader/humanizer)：30 条 pattern 的 humanizer skill（MIT）。启发了英文的句子级痕迹：回避系动词、否定式排比、同义词循环、假范围、结构预告、按改动写而非按现状写。
- [hardikpandya/stop-slop](https://github.com/hardikpandya/stop-slop)：AI slop 检测 skill（MIT）。`assets/final-pass-checklist.md` 里那套可选的五维打分（直接 / 节奏 / 信任 / 真人感 / 密度）来自它。

中文：
- [op7418/Humanizer-zh](https://github.com/op7418/Humanizer-zh)：24 条 pattern 的中文 humanizer skill，本身是 blader/humanizer 的中文改编（MIT）。启发了中文轨里"回避系动词'是'"和"同义词循环"两条。
- [yage.ai《AI 中文翻译腔》](https://yage.ai/share/ai-chinese-translationese-20260418.html)：对中文翻译腔的拆解（用身体动作词写抽象 / 形容词加冒号替读者下判断 / 抽象名词当主语）。启发了 `references/chinese-patterns-to-remove.md` 的"翻译腔层"。
- [X 上的 @dotey](https://x.com/dotey/status/2022774029220749538)：关于去 AI 味提示词技巧的讨论（身份设定、负向约束），影响了"改写心态"一节和中文改写提示词块。

AI 写作研究（1.9.0 新增）：
- [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing)：社区维护的 AI 写作特征清单（2026 年 10 月版）。2026 年中期的新词表、资料空白式含糊、句尾追加的"凸显了……""确保了……"式点评、占位符和 `utm_source` 残留、"挑战与展望"式收尾，以及"不能单独当证据的特征"都参考了它。
- [Graphite 的 2026 年模型痕迹统计（TechCrunch 报道）](https://techcrunch.com/2026/10/01/opus-5-5-loves-to-tell-you-this-matters-and-other-ai-writing-tells/)："this matters" / "why X matters"、"dependable"、2026 年对比句变体和破折号减少的各模型数据来源。
- [《消除"罪证"：给写作去除"AI味"的不完全手册（2026版）》](https://eu.36kr.com/zh/p/3824601267196037)（蒋雨恬，原发于公众号「有三思 U Sense」，36氪授权转载）：过度拔高、"最"字泛滥（豆包体）、学术套话开头、虚假范围，以及有人因两个破折号被误判的例子，都参考了这篇。

这些都是各自独立、各有边界的项目和文章，本仓库只借鉴思路，没有用它们的代码。如果你是其中某个项目的维护者、想调整致谢写法，欢迎开 issue。

## 合规使用

这个 skill 只改写法。稿子里已有的 AI 生成声明和平台标识会原样保留；学习模式只学你本人的风格，或者你已获授权代写的人。发布时要不要标注 AI 生成，由你按当地法规（比如《人工智能生成合成内容标识办法》、欧盟 AI Act）和平台规则决定，包括禁止或要求标注 AI 内容的子版块。

## 贡献

新增 pattern、benchmark、场景预设的规则见 [CONTRIBUTING.md](./CONTRIBUTING.md)。

## 许可证

本项目采用 MIT 协议开源，见 `LICENSE`。

## 贡献说明

- 保留原意，不要在润色过程中改动事实。
- 优先给出具体改写，不要给空泛风格建议。
- 只有在结构确实帮助读者时才保留结构。

## 最近更新

**1.10.0**：补上合规护栏。AI 生成声明和平台标识一律保留，学习模式只学本人或已授权的风格，Reddit 预设遵守子版块的 AI 规则。

**1.9.0**：跟上 2026 年新模型的写法（"this matters"、"not simply X"、破折号变少、中文的过度拔高和"最"字泛滥、占位符和追踪链接），新增一份"不能单独当证据的特征"，并修掉 skill 自己违反自身规则的地方。每个版本的完整说明见 [Releases](https://github.com/weijt606/anti-vibe-writing/releases)，全部历史记录见 [CHANGELOG.md](./CHANGELOG.md)。
