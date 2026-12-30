# Rewrite Playbook

Use this playbook for rewriting, generating, or matching Chinese style.

For generation, structural rewriting, dense short copy, or repeated revision drift, first use [Whole-Artifact Writing](whole-artifact-writing.md). These passes are editing lenses, not a one-way pipeline: a failed evidence or whole-work check returns to the relevant decision.

## Pass 0: Lock Scope And Register

Use the [scope contract](../SKILL.md#scope-contract) to distinguish editing, developing an argument and adding material. Keep editorial notes, reference samples and the draft separate. A source that supports one sentence need not support the next.

Choose the register before editing sentences. When a reference is present, first decide whether the user wants its logic, structure, register, rhythm, wording, or visual organization.

## Pass 1: Rebuild Substance When Authorized

For fiction or narrative nonfiction, do not reduce the story to one "real point" or make every detail serve an explicit thesis. Use the scene, POV, character, information, and whole-work gates in `fiction-narrative-register.md` and preserve productive ambiguity.

For nonfiction:

1. Identify the question or working claim. Keep it provisional while examining the material; do not force every paragraph back to it.
2. List the reader, occasion, and desired action.
3. Build a private material ledger: facts, actions, numbers, examples, contrasts, conditions, failures, costs, and results that the source actually supports.
4. Match the planned length and section count to that ledger. Research, ask, narrow, or shorten when the material cannot carry the requested expansion.
5. Use the [evidence gate](core-quality-gates.md#evidence-gate) for missing support. Reserve placeholders for essential facts in working drafts.
6. Within scope, cut repetition that does not change reader understanding or action.
7. Add specificity only when it is grounded in the prompt, files, examples, or user-provided context.
8. Before line editing, apply the [Adjacent-Passage Continuity Gate](core-quality-gates.md#adjacent-passage-continuity-gate). Check why each paragraph leads to the next, not only whether both contain useful information. Repair missing premises within scope; do not turn this internal review into an outline in the final prose.

Before drafting a personal, opinion, forum, brand, or public-facing article, also set the knowledge position:

- who is speaking or responsible for the judgment
- why they know or care about this subject now
- what evidence changed or supports the judgment
- what remains inference or uncertainty

Do not expose this as a questionnaire in the final copy. Use only the parts supported by the source. A visible knowledge position may be carried by evidence selection and judgment boundaries without adding `我`.

Useful replacements:

- "提升用户体验" -> name which user, which moment, and what gets easier.
- "形成闭环" -> name the actual handoff, feedback, or decision point.
- "赋能业务" -> name the capability added and who uses it.
- "具有重要意义" -> name the consequence if it is ignored.

## Pass 2: Set the Register

Choose the register before editing sentences.

### Article / Opinion

- Lead with a concrete observation or claim.
- Let each paragraph add a fact, action, example, distinction, condition, consequence, decision, or useful answer. Rephrasing the previous paragraph is not development.
- Use examples and limits to make the stance believable.
- Avoid "本文将" and "通过本文".

### Analysis / Report

- Keep professional tone, but replace slogans with decisions, risks, evidence, and next actions.
- Use headings that name the finding, not the category.
- State uncertainty and assumptions that affect the finding or decision plainly, near the affected claim. Develop the strongest supported judgment rather than listing unknowns.
- For executive, decision, research, or data-led material, also read `executive-report-register.md`.

### Proposal / Sales Material

- Translate benefits into client-side effects.
- Avoid generic "降本增效" unless paired with a mechanism.
- Keep credibility higher than excitement.
- For client-facing marketing, operations, CRM, private-domain, KOC, or strategy decks, also read `client-proposal-playbook.md`.
- Replace service-item language with a decision chain: client problem -> why it happens -> what mechanism solves it -> how it runs -> how it will be judged.

### Whitepaper / Case Study

- Separate confirmed case facts, observed results, interpretation, general method, and editorial suggestions.
- Keep public editorial professionalism without turning the case into a capability brochure.
- Read `whitepaper-case-register.md`.

### Social Post

- Start close to the user's lived scene or contradiction.
- Keep rhythm varied; not every line needs to be a punchline.
- Avoid fake intimacy, fake confession, and excessive emoji unless the platform style requires it.

### Fiction / Narrative Nonfiction

- Read `fiction-narrative-register.md` before editing.
- Lock POV, narrative distance, character knowledge, time handling, and genre promise.
- Diagnose scene change, character choice, information release, dialogue action, world pressure, interiority, and ending before line-level cleanup.
- Preserve plot beats and scene order at L1/L2. Report upstream L3/L4 problems instead of disguising them with cleaner prose.
- Do not apply the business actor/action gate or a banned-word list mechanically to narration.

### Email / Internal Comms

- Make the ask, owner, deadline, and context explicit.
- Use plain courtesy, not ornate politeness.
- Remove defensive filler.
- For SOPs, rollout plans, ownership tables, or project follow-ups, also read `internal-ops-register.md`.

### Script / Speech

- Write for the ear. Shorten nested clauses.
- Use spoken transitions rather than essay transitions.
- Keep one beat per sentence where possible.

### Translation / Localization

- Preserve meaning and information order when accuracy matters.
- Recast English-like nominal structures when they make the Chinese awkward or obscure the relationship; retain established technical nouns and natural Chinese abstractions.
- Do not add local idioms that change tone or authority.

## Pass 3: Line Edit

- 说明性正文按[自然中文](core-quality-gates.md#natural-chinese-gate)和[读者信任](core-quality-gates.md#reader-trust-gate)检查句子。删去一句铺垫或一层修饰后，连读前后句，确认话题、视角、条件和判断力度仍接得上。保留必要的承接和教学解释。
- 遇到几句长短相同、四字词排成一串，试着逐项说清它们各自增加了什么。确有并列关系就保留。对客提案有材料支持时，讲清服务会改变客户的哪个环节。
- 口播、演讲、对白和口语稿要念一遍。听听停顿是否自然，拿掉刻意的亲昵和强调后，能否听出这个人本来的语气。叙事中保留有意的重复、省略和停顿。

## Detail Function Gate

Concrete writing is not automatically human writing. Keep a detail only when it changes at least one of these:

- what happened or what happens next
- how the reader understands cause, risk, cost, relationship, or choice
- what a character notices or can do in the current scene
- what a user, client, operator, or decision-maker needs to judge

For nonfiction, unsupported times, weather, gestures, rooms, dialogue, customer reactions, and personal experience are fake specificity. For fiction, details may be invented when authorized, but they must belong to the viewpoint, pressure, action, or atmosphere of the scene rather than decorate every passage in the same way.

## Pass 4: Meaning And Language Check

Before output, use the foundation and genre checks selected in `SKILL.md`: `core-quality-gates.md` for factual or explanatory prose, and the narrative or script checks for scenes and dialogue. In narrative nonfiction or factual commercial scripts, use core evidence checks for factual claims without imposing explanatory-prose structure on the scene. When meaning and genre fit are already sound but residual surface patterns remain, consult `trace-patterns.json`.

Run the gate in the chosen register. Do not treat professional density as an error by itself.

Revisit wording when:

- framework nouns conceal a needed action or relationship
- a claim meant to distinguish this brand or project is interchangeable because it lacks the available supporting detail; a valid general definition or method need not be brand-exclusive
- an execution instruction does not tell its actor what to do; this actionability test does not apply to observations, explanations, qualifications, or open questions
- an execution-table cell only names a desired result instead of the work; category labels in other table types may be appropriate

Do not rely on banned-word scanning. A sentence can pass the blacklist and still fail this gate.

## Voice Matching Procedure

按[参考稿校准](reference-style-calibration.md)选择这次要学的表达特点。当前样本与场合优先于旧档案。整稿改写时，可就有代表性的原段记下观察、位置和反例，供本次比对。不要从少量样本推断永久禁忌。

读录音转写时，先分清本人、提问者和转述对象。观察本人从哪里讲起，何时举例、追问、改口或下判断，哪些词在这些时刻自然出现。比如讲到一半说“等一下，我把两件事弄混了”，这次改口可能正是听众理解他为何改变看法的关键。整理成口播时可以略去无意重复的音节和转写噪声，逐字稿依委托保留原话。

在原稿允许的顺序内，用本稿事实试着说一遍。对照样本听它怎样转念、怎样收住。别搬用样本经历或采访人的口头禅，也不要把每一段都套成同一种起手式。

## Response Formats

按 [Output Contract](../SKILL.md#output-contract) 交付。普通润色直接给成稿。用户要主要调整或长文写作依据时，简要说明影响读者理解的选择。

- **只审不改**时，按指定范围指出原句、问题和理由。需要修改方向时再给建议。
- **改稿并逐句对照**时，先交完整改稿，再按原文顺序列「原句 | 改后 | 原因」。检查每句，默认只列确有问题的句子。原句照录，改后栏与正文一致，整句删除标明“删除”，拆合句要看得出对应关系。用户给了编号就对应原条款，并说明在这里造成什么问题。复查成稿时把引用原文的对照表放在一边。
