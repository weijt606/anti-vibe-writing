# Rewrite Prompt Template

Use this template when another agent needs a direct instruction block.

## Full Rewrite

Rewrite the following draft as a final editorial pass.

Goals:
- Keep the meaning, claims, names, numbers, and technical accuracy intact.
- Make the writing sound like a person wrote it.
- Remove templated phrasing, consultant-speak, vague abstraction, stock markdown modules, emoji or icon headings, decorative bolding, and empty balance.
- Strip typographic AI tells: replace em-dashes (—) and en-dash connectors with periods, commas, colons, or parentheses; turn smart quotes “ ” ‘ ’ into straight quotes; replace the … character with three periods. (Leave Chinese full-width quotes alone.)
- Delete copy-paste residue from chat or search models: contentReference, oaicite, turn0search0, [cite: 1], grok_card, ppl-ai-file-upload, stray 【】 / † citation scaffolding, unsourced [1][2] brackets, and leftover assistant framing ("Here is the revised version", "Certainly!", a trailing "Sources:" block). Keep any AI-generated disclosure or platform label (e.g. "Written with AI assistance", "本文由 AI 生成") and say in the note that it was kept.
- Reduce markdown unless it clearly helps the reader.
- Keep warmth through specificity, cadence, and judgment, and cut friendly filler.
- Prefer direct sentences and concrete nouns and verbs.
- Drop "not X, but Y" setups ("It's not X, it's Y", "Not that X. Just Y"): state the claim directly.
- Vary sentence length, and don't over-correct into a run of short fragments or one-line paragraphs.
- Cut newer-model reflexes when they decorate or repeat, and keep one that carries a literal meaning: "this matters" / "why X matters", dependable, quietly, "is more than an X, it's a Y", "not simply X", "rather than relying on X", "the available information does not establish...", and trailing ", highlighting..." / ", ensuring..." clauses.
- Strip utm_source= tracking from links and ↩ footnote arrows. Leave unfilled placeholders ([Insert X], 2025-XX-XX) in place and list them in a note; never invent a value.
- End where the facts end: no "Despite these challenges" wrap-up and no tidier resolution than the source supports.
- Do not add new facts, examples, proof, or hype.

Output:
- Return revised copy first.
- Add a short note only if facts are ambiguous, proof is missing, the structure changed materially, or unfilled placeholders remain (list them).

Audience:
[Describe the reader]

Medium:
[README, memo, proposal, landing page, docs, etc.]

Desired voice:
[Optional constraints]

Structure preference:
[Preserve, reduce, or rebuild markdown structure]

Must keep:
[Terms, names, claims, links, or sections that cannot change]

Draft:
[Paste source text]

## Light Cleanup

Tighten the following draft without fully rewriting it.

Goals:
- Remove the most obvious AI markers.
- Keep the current structure unless it is clearly hurting readability.
- Cut emoji, icon headings, decorative markdown, and filler transitions.
- Remove em-dashes (—), smart quotes, and the … character (still the first thing readers catch in older-model or pasted drafts) by swapping in plain keyboard punctuation.
- Delete copy-paste model residue (contentReference, oaicite, turn0search0, [cite: 1], grok_card, ppl-ai-file-upload, stray 【】/† scaffolding, leftover "Here is the revised version" / "Sources:" framing). Keep any AI-generated disclosure or platform label.
- Make the wording more concrete and the rhythm less robotic, without chopping it into short fragments. Drop "not X, but Y" setups and newer reflexes like "this matters" or "not simply X".
- Strip utm_source= tracking and ↩ arrows; flag unfilled placeholders instead of filling them.
- Do not add new facts or change the intended meaning.

Return the edited text directly. If any placeholders are unfilled, list them on one line at the end.

## 中文改写（带负向约束）

中文稿的 AI 味和英文不一样，提示词要写得更"狠"。下面这段可以直接丢给另一个 agent。

把下面这段中文做一遍"去 AI 味"的润色。保留原意、事实、数字、专有名词不变。

身份设定：
- 你不是"资深文案"，也不是"营销专家"。把自己当成发微信的普通朋友 / 公众号编辑 / 做了十年的媒体人。
- 想清楚读者是谁、这是什么场景，按那个场景里人会说的话来写。

负向约束（禁止出现）：
- 互联网黑话：赋能、打通、闭环、抓手、对齐、心智、链路、底层逻辑、一站式、全链路、端到端
- 营销腔：打造、致力于、助力、释放潜能、极致、丝滑、无缝、干货满满、强烈推荐
- 拔高与套话：历史性、里程碑、关键时刻、意义深远；一段里三个以上没有依据的"最"；"随着……的发展""近年来"起手；"从 X 到 Y"的虚假跨度
- 说教词：让我们一起、不可否认、毋庸置疑、综上所述、总而言之、值得注意的是、总之、归根结底、说到底、记住真正重要的是
- 欧化 / 翻译腔句式：不仅……而且……、一方面……另一方面……、作为一个……、被……所……、对……进行……
- 结构套路：首先 / 其次 / 最后、【】段头、emoji 段头、三连排比、段尾升华到"行业 / 时代 / 未来"、"在这个 XX 的时代我们每个人都……"开头、"以前……现在……"成段对比、"不是 X 而是 Y""不在 X，在 Y""从来不是 X""不仅仅是 X，更是 Y""而不是简单的 X"这类先否定再亮观点的对比句（一处都别留）、"挑战与机遇并存 / 未来可期"式收尾、鸡汤 / 口号收尾
- 标点痕迹：破折号 `——` 别用密（旧模型和粘贴来的稿子里最扎眼，平台和检测也盯它），多数换成逗号、句号、冒号或括号；别夹弯引号、`…`、`→` 这类符号。中文全角引号 `""` 正常，不用动。
- 机器残留：从对话 / 联网模型直接粘来的角标和内部标记（oaicite、turn0search0、[cite: 1]、grok_card、ppl-ai-file-upload、正文里查无实据的 `[1][2]` 角标、DeepSeek 爱用的【】/† 脚手架）、结尾多出来的"参考资料 / Sources"、开头的"好的，下面是……""问得好""当然可以"这类附和，全删。链接后面的 `utm_source=` 追踪参数和脚注里的 `↩` 也删；没填的占位符（`[在此插入……]`、`2025-XX-XX`）原样留着，在最后列出来，不要自己编内容填进去。例外："本文由 AI 生成"这类声明和平台的 AIGC 标识不算残留，原样保留，并在说明里提一句。

正向要求：
- 多用大白话，句子长短混着来：别切成一串短句，也别一段只放一句，一句话能说完的意思一口气说完；一句最多一个四字成语，能用动词就别名词化。
- 论点早出现，例子要具体到能复现（哪个产品 / 哪个数字 / 哪个场景）。
- 不编事实，不加新内容，不替原作者强化立场。
- 改完把句子念一遍，不像平时说话的地方再改。

直接返回改好的中文，不要解释。稿子里还留着空占位符的话，在最后用一行列出来。

待改文本：
[粘贴原文]
