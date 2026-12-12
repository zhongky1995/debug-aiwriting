# Client Deck Narrative Gate

Use for a new multi-page client deck, turning an approved outline into copy, or authorized story repair. Preserve agreed decisions, page roles, order, count and wording where fixed. Check for problems at any scope. Revise structure only where authorized. Use the guidance below as private editorial checks.

## 1. Check at each change of form

- **大纲到页稿。** 先按顺序读大纲中的核心问题和判断，留意已经确认的取舍。接着只读新标题和必要的副标题。若原先讲三种业务能力，新稿却只剩一个案例的三个操作步骤，把丢失的能力与分工变化恢复到显眼位置。
- **页稿到成品。** 先按目标读者实际能看到的内容阅读。管理层独立阅读时不能依赖演讲备注。为每个关键结论找到原句、数据或图中的可见关系，核实省略、图例和标注有没有改变含义。
- **反馈到复验。** 找出新稿增加了什么、失去了什么。局部新增的例子如果挤掉了核心问题，调整主次再读。若分段制作，接缝处由统稿人连读。单页复述、排版验收和证据核查各自只能回答一部分问题。

When drafting text alone, apply the checks to the copy available. Do not require a rendered file, a public checklist, or an extra approval step.

## 2. Write the narrative contract first

Before outlining pages, lock:

- **Reader**: one primary decision-maker, not a list of unrelated roles.
- **Reading moment**: what happened just before they received the deck.
- **Reader decision**: what judgment should change after reading.
- **Entry problem**: a situation the reader already recognizes without learning new terminology.
- **Mother question**: the single question the deck answers.
- **Mother claim**: one sentence the deck earns; it must change the reader's interpretation or choice.
- **Proof anchor**: the strongest case, artifact, result, or observed change that makes the claim credible.
- **Claim boundary**: what the evidence does not prove.
- **Artifact function**: break-ice, proposal, sales follow-up, keynote, or reference document.

Recover missing context from the brief and approved materials. If evidence is limited, use a narrower claim, a proposed test or a clearly marked illustration. Ask only when a missing choice prevents a useful answer.

## 3. Choose a story engine

Use one dominant engine:

### Evidence-led break-ice deck

Recognizable work problem -> anchor case -> general diagnosis -> method extracted from the case -> consequences -> proof portfolio -> why this team.

Use this for a small or unfamiliar brand. Earn insight from evidence instead of asking the reader to trust a long theory section.

### Decision-led proposal

Client decision -> current constraint -> strategic choice -> mechanism -> execution -> proof -> risk/boundary -> requested decision.

### Belief-change deck

Existing belief -> contradiction -> evidence -> better explanation -> implications -> proof -> conclusion.

Do not mix all three engines. A taxonomy, service catalogue, and methodology lecture are supporting material, not story engines.

## 4. Build a causal page ledger

For every page, record:

| Field | Required answer |
| --- | --- |
| `reader_question` | What question is active in the reader's mind here? |
| `page_answer` | What new answer does this page provide? |
| `evidence` | What artifact, fact, case, example, or observed change supports it? |
| `proof_level` | Fact, inference, hypothesis, capability evidence, MVP, deployed use, or verified result |
| `why_now` | Why must this page appear at this exact point? |
| `next_dependency` | What question does this answer create for the next page? |
| `removal_consequence` | What breaks if this page is removed? |

For a close, record the requested decision in place of a next page. For parallel options or workstreams, identify the common decision and what distinguishes them. If a page adds no discernible value, recover its agreed purpose first. Merge, move or delete only within scope.

## 5. Run the hard gates

### Buyer-recognition gate

- The opening names a concrete work situation, decision, risk, or desired change.
- For a company-introduction or break-ice deck, the opening also states what the company changes or produces in those situations. An industry-level “why has the market not changed?” question does not pass by itself.
- The reader does not need to accept the author's terminology before understanding the problem.
- The opening pages show what would change for the reader. A title slide may simply identify the proposal.

### Early-proof gate

- In an introductory pitch, show relevant evidence early enough to earn the first major claim. If none exists, describe the proposed demonstration and what it can test.
- For an unfamiliar brand, proof precedes or immediately follows the first major insight.

### Causality gate

- Each dependent page answers a question raised by what came before.
- Test whether reversing dependent pages would leave the reader missing a premise. Parallel comparisons can be interchangeable when they share a clear question.
- Identify what the reader would lose if a page disappeared. Check against agreed roles and scope before changing the sequence.
- A taxonomy does not interrupt the main causal chain unless the reader needs it to make the next decision.
- Avoid redundant closing summaries. Distinguish a single case illustrating a mechanism from evidence for a company-wide diagnosis.

### Claim-evidence adjacency gate

- Put proof beside the claim it supports; do not postpone all evidence to a late case section.
- Do not use cases merely to illustrate a theory already declared true.
- State observable change before generic value language.
- Keep deployed use, MVP, engineering asset, collaborative sample, and proposed solution distinct.

### Artifact-process-system gate

Classify what an artifact can actually prove before writing the case page:

- **Observed result**: a sample, screenshot, report, or finished file proves that this result exists. It does not by itself prove how it was produced.
- **Documented process**: logs, source files, operating records, handoff materials, or reproducible steps may support a process claim. State whether the process was observed, reconstructed, or merely proposed.
- **Implemented system**: runnable code, interfaces, stored state, model or tool calls, tests, or deployment evidence may support a system claim at the verified maturity level.
- **Business effect**: efficiency, revenue, conversion, quality improvement, adoption, or organizational change requires corresponding outcome evidence; a product or sample is not enough.

Do not promote an observed result into a documented process, an assumed process into an implemented system, or an implemented system into a business effect. If the available artifact only proves the result, describe the surrounding process as a requirement, production logic, or delivery method—not as a verified feature of that case.

### Term-debt gate

- Every new term must remove more confusion than it creates.
- Introduce a term only after the reader understands the underlying problem.
- Define terms through a concrete example or visible operation, not a second abstraction.
- Do not give separate pages to terms that can be explained inside one case or mechanism page.

### Ending-delta gate

- The closing states what the reader now understands that was not clear on page 1.
- It identifies why this team is credible or distinctive using evidence already shown.
- It does not repeat the deck's vocabulary as a capability list.

### Adversarial merge/delete challenge

Do not accept a page's self-written `PASS` explanation at face value. When page count and order are open to revision, test the strongest alternative before declaring `NARRATIVE_PASS`. For fixed pages, compare how well each one performs its assigned job instead.

1. Name the strongest candidate pair to merge and the strongest candidate page to delete.
2. Draft the merged/deleted sequence in one or two sentences.
3. Compare what the shorter sequence loses.
4. Keep the original only when the loss is specific, material to the reader's decision, and not recoverable on an adjacent page.
5. If a page is fixed, preserve it and recover its approved contribution. If only a structural change would solve the issue, flag that limitation within the brief.

When the same writer both creates and audits the deck, perform this challenge as an adversarial second pass and default ambiguous calls to `NEEDS_WORK`. Prefer independent review when another reviewer or thread is available.

## 6. Check what a case demonstrates

For an implementation case, use the applicable questions below. Select the order that serves the reader and the claim. An illustrative case can show a proposed mechanism without an observed result.

1. **Situation**: Who was doing what recurring work?
2. **Failure or friction**: What concrete step, risk, delay, inconsistency, or handoff problem existed?
3. **Intervention**: What did the system actually read, compare, generate, call, record, or route?
4. **Human responsibility**: Where did a person judge, approve, edit, or own the final result?
5. **Observable after**: What formal artifact, system state, trace, reusable rule, or changed handoff now exists?
6. **Evidence surface**: Product screenshot, formal deliverable, run record, source trace, test, or usage statement.
7. **Status and boundary**: Deployed, MVP, prototype, engineering asset, collaborative sample; state what is not verified.

Avoid generic labels such as “案例价值” or “这个案例证明” when the visible before/after and evidence can carry the conclusion.

## 7. Small-brand guidance

For an unfamiliar company or studio:

- Lead with a recognizable work problem and an unusually concrete proof anchor.
- Extract insight from the case; do not spend a long opening teaching the market.
- Use professional judgment to explain why the work changed, then show that the same method travels across cases.
- Close on relevant strengths the material has demonstrated and the decision the audience is ready to make.

## 8. Handoff

Pass the approved question, strongest supported answer, evidence limits and links to adjacent pages to anyone handling layout or later edits. Check the text before compressing it. When a claim changes, revisit dependent pages, diagrams and notes. Preserve unaffected work.

Example of a lost relationship in a phased plan: “完成试用 → 推广到其他网点” leaves the decision unexplained. If the approved test is independent diagnosis at the same quality, write “先让第二个网点独立完成初诊。复核确认质量达标后，再决定哪些故障类型适合推广。” Without such a criterion in the brief, distinguish a suggested criterion from an agreed one.

## 9. Release labels

Use these labels separately:

- `NARRATIVE_PASS` / `NARRATIVE_BLOCKED`
- `EVIDENCE_PASS` / `EVIDENCE_BLOCKED`
- `LANGUAGE_PASS` / `LANGUAGE_BLOCKED`
- `EXTERNAL_BOUNDARY_PASS` / `EXTERNAL_BOUNDARY_BLOCKED`
- `PRODUCTION_PASS` / `PRODUCTION_BLOCKED`

Use labels internally where useful. Only call a deck externally releasable when all five pass. For a text-only assignment, assess the requested text without claiming production checks.

`NARRATIVE_PASS` applies to the reviewed artifact level only. A page ledger can pass while actual page copy, layout, or final deck remains blocked; re-run the gate whenever the artifact advances or the story changes.
