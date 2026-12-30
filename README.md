# Debug AI Writing

一个用于中文写作诊断、改写和质量检查的 Codex Skill。

它处理的不是“怎样骗过 AI 检测器”，而是实际写作问题：空泛套话、错误动宾关系、模板化结构、所有场景使用同一种语气、参考稿模仿失真、长文漏改，以及内外口径混用。

默认原则是：**先判断读者、场景和文体，再去 AI 味。** 专业方案保留策略感，白皮书保留证据和编辑空间，内部 SOP 保留执行效率，人物口播才使用口语和角色声音检查。不会把所有内容统一改成聊天语气。

先区分委托人、最终读者和文中讨论的人，再选择成稿需要的信息；交给同事阅读的材料也不应依赖编写对话。对“像免责声明、没有有用内容”的稿子，补回读者需要的答案、判断、解释或购买理由。限定语按是否改变理解、决定、承诺或安全操作取舍，通常说一次。保真不等于保留全部材料：编写与核验过程留在工作记录，必要条件和来源按文体保留，不默认附自检说明。

## 整体写作与修改

生成、结构重写、高密度短文和多轮修改会使用 `references/whole-artifact-writing.md`：先明确读者结果、不可丢失的信息、取舍顺序和组织方式，再按内容功能完成判断。分析可以拆开，正文统一成稿；短文不必先扩成长文，也不按要求逐项拼段落。

每轮修改都比较整篇的收益与损失。局部反馈不会自动覆盖原目标，明确变更目标则更新写作依据；事实纠错必须落实。验收检查读者从成稿实际得到什么，合格后允许不再修改。普通病句或局部润色保持轻量处理。

## 主要能力

### 1. 场景与文体匹配

先识别材料给谁看、在什么渠道使用、读者需要做什么判断，再选择合适的表达尺度。支持：

- 客户方案、营销策划和销售材料
- 白皮书、案例、行业报告和研究结论
- 管理汇报、内部通知、会议跟进和 SOP
- 邮件、社交内容、演讲和个人文章
- 品牌口吻、个人口吻和参考稿风格对齐
- 创意方向、活动主题和内容选题筛选
- 小说、短篇和叙事非虚构的视角、人物、对白、描写与章尾调试
- UGC/KOC/KOS、短视频口播和人物独白

复合任务按基础规则、主要文体和触发条件选择参考，并在起草、整篇修改、反馈处理和交付复核阶段分别读取。说明性与事实性正文先读核心质量规则；小说和人物对白由对应文体规则约束。参考数量不作硬上限，也不默认加载全部文件。

社媒成稿使用 `references/social-content-register.md`，区分共鸣、实用、产品、观点与叙事的主要任务。它检查读者为什么停留、下一张图增加什么、结尾留下什么，以及广告中的真实购买理由；不把情绪内容都改成三步建议，也不把长度、价格次数或连贯性当成内容吸引力的证明。营销方案与人物口播仍使用各自的规则。

### 2. 控制修改边界

把改稿分为四级：

- `L1`：只修病句、搭配和局部 AI 痕迹
- `L2`：重写语言，保留事实、结构和章节职责
- `L3`：重组结构或页面逻辑
- `L4`：补充分析、方法、案例或创意

“优化口径”“去 AI 味”默认按 `L2` 处理。只改表达时保留原有判断和出处，缺依据的地方在稿外求证。普通改稿直接交成稿，要求逐句对照时再附原句、改后和原因。

### 3. 修复真正的 AI 写作问题

重点检查：

- 主体、动作、对象、条件和可见结果之间是否成立
- 动词和宾语是否符合真实中文
- 结果是否被伪装成可执行动作
- 结论和因果是否超过原始证据
- 现有材料是否足以支撑目标篇幅和章节数量
- 新段落是否增加了事实、动作、例子、区别、条件、后果或决策
- 相邻句段的关联是否清楚：有没有把必要前提、适用条件或推理留给读者猜；删套话时有没有一起删掉必要的承接
- 开场是否假定了读者的误解，渲染和反转有无事实依据，句尾是否强行追加意义
- 权威归因是否有明确来源
- 术语是否为了避免重复而漂移
- 结构、段落、标题和结尾是否套用同一模板
- 清理以后是否变成统一、干硬、没有场景差异的语气
- 具体细节是否真的改变理解，而不是用天气、神态和精确时间装饰现场

专业术语不是一律删除。只要它确实对应目标、机制、角色、阶段、指标或执行对象，就可以保留。可机器匹配的短语和正则只维护在 `references/trace-patterns.json`，避免多份清单互相漂移。

### 4. 整篇覆盖与修正传播

多页文档会先建立覆盖清单，再检查标题、正文、表格、图注、脚注、总结行和版本说明。用户指出一个问题后，会把它抽象成同类模式，扫描全文，而不是只修示例句。

### 5. 参考稿与个人口吻

使用参考稿前，先区分用户想借的是逻辑、结构、专业程度、节奏、措辞还是视觉组织，避免把“参考思路”误做成全文仿写。

按委托参考个人口吻。录音转写要分清说话人，听本人怎样引出话题、转念和下判断。用户明确要求长期沿用的偏好才写入获授权的本地口吻档案。开源版不默认携带任何人的私人写作风格。

风格特征需要对应具体原文段落，不凑固定数量；当前用户反馈优先于从作者样本推断的习惯。观点文章允许停在事实、困难或未解决的问题上，有依据的结论仍应保留。

没有第一人称也可以有明确声音。Skill 会检查谁在作判断、依据来自哪里、哪些内容仍是推断，以及判断到哪里为止，不会用虚构亲历替文章增加“人感”。

### 6. 事实与内外口径

保留原稿中的事实、数字、证据等级和业务边界。对外材料会检查内部代号、内部指标、人名、未公开数据和只有团队内部才懂的表达，选择翻译成读者语言或删除。

## 场景参考

| 任务 | 主要检查 | 参考文件 |
| --- | --- | --- |
| 通用说明性写作 | 责任关系、证据、语域和自然中文 | `references/core-quality-gates.md` |
| 独立论证与讨论整理成文 | 未参与讨论的读者能否弄懂关键判断的依据和条件 | [解释与论证](references/whole-artifact-writing.md#explanation-and-argument) |
| 长文改写与生成 | 结构、节奏、口吻和具体程度 | `references/rewrite-playbook.md` |
| 客户方案与对客策略稿 | 客户问题、判断、机制、执行证据 | `references/client-proposal-playbook.md` |
| 营销策划 | 目标、策略、角色、节点、平台与验收 | `references/marketing-strategy-register.md` |
| 社媒图文与信息流广告 | 选题切口、阅读推进、读者收获与真实商业承接 | `references/social-content-register.md` |
| 白皮书与案例 | 行业价值、证据层级、可摘用表达 | `references/whitepaper-case-register.md` |
| 管理汇报与研究结论 | 决策信息、数据口径、风险和建议 | `references/executive-report-register.md` |
| 内部执行材料 | 责任、动作、时间、交付和异常处理 | `references/internal-ops-register.md` |
| 参考稿对齐 | 参考维度、风格合同和事实隔离 | `references/reference-style-calibration.md` |
| 表层痕迹复核 | 刻意渲染、重复措辞、模糊归因、句尾伪分析、聊天与格式残留 | `references/trace-patterns.json` |
| 小说与叙事非虚构 | 场景发动、视角边界、人物选择、信息释放和整体读感 | `references/fiction-narrative-register.md` |
| 人物与短视频脚本 | 人物声音、口语、画面分工和叙事结尾 | `references/ugc-persona-script-register.md` |

## 使用示例

普通改稿：

```text
[$debug-aiwriting] 帮我优化这段表达，保留事实和专业程度，只处理语言问题。
```

小说诊断：

```text
[$debug-aiwriting] 帮我看这一章为什么还有 AI 味，区分语言问题和结构、人物、视角问题，不要未经允许改剧情。
```

客户方案：

```text
[$debug-aiwriting] 检查这份营销方案的对客口径。不要改策略结构，重点修空话、假动作和不自然的动宾搭配。
```

参考稿对齐：

```text
[$debug-aiwriting] 参考这份 PDF 的专业表达和页面节奏，不照搬事实和结构，重写当前逐 P 稿。
```

长文覆盖：

```text
[$debug-aiwriting] 全文优化这份白皮书，标题、表格、图注和结尾都要检查，不要只改正文段落。
```

个人口吻：

```text
[$debug-aiwriting] 按我提供的文章提取口吻规律，再改这篇内容。不要套通用自媒体语气。
```

人物脚本：

```text
[$debug-aiwriting] 检查这批人物口播。隐藏人设标签后仍要听得出差异，不要让旁白复述画面，也不要为了自然感编造新细节。
```

## 自动审计工具

工具只负责定位风险，不代替人工判断。

### 多页文本覆盖

```bash
python3 scripts/audit_surfaces.py <文件路径> --output <清单.json>
```

支持 Markdown、纯文本、HTML/XML、DOCX 和 PPTX。用于盘点标题、正文、表格、图注、脚注、讲者备注和高风险表达。用户明确否定某个词或短语时，可通过 `--term` 加入本轮扫描。

检查文章、长帖或连续叙事文本时，可显式启用长文形状检查：

```bash
python3 scripts/audit_surfaces.py <文章路径> --profile prose --output <清单.json>
```

`prose` 模式额外提示相邻标题与正文首句重复、主干过晚、长句中 `的` 过密、重复段首、连续短促单句段、段落节奏过于统一和短距离混用多套比喻。请结合语境复核。PPT、表格、SOP 和特殊版式默认不启用这组检查。

### DOCX 人物脚本库

```bash
python3 scripts/audit_ugc_scripts.py <脚本.docx> --output <报告.json>
```

需要比较原稿与改稿时：

```bash
python3 scripts/audit_ugc_scripts.py <改稿.docx> --baseline <原稿.docx> --output <报告.json>
```

该工具检查重复脚本、元数据缺口、结论公式、口吻集中、末格误删和疑似结尾拖尾。报告是复核线索，不会自动证明稿件已经自然。

### 行为回归语料

```bash
python3 scripts/validate_behavior_cases.py
```

`evals/behavior_cases.json` 包含跨场景用例，记录修改范围、参考规则、字面约束和需评价的语义行为。用例覆盖强行回扣结论、假设例子冒充依据、用户反馈优先于参考习惯，以及保留有依据的判断和未解问题；个人口吻用例使用实际测试段落，不预先给出风格标签。相邻段落用例检查缺失的推理、已经连贯时不过度补桥，以及不能为了顺滑而编造因果。社媒用例检查共鸣被过早改成教学、硬广只剩边界说明、连续反馈变成字数与价格配额、整批推进同质化，以及参考仿形和强造品牌独占卖点。

免责声明式表达用例还检查：有已知服务流程时能讲清用途，小白解释补足关键机制，缺少效果数字时仍能作出有依据的判断；同时保留延期承诺、必要安全条件和影响投入决策的数据缺口。简短完整的定义允许保留，材料薄时允许交付一句可用介绍，不靠虚构卖点或缺口清单扩写。

脚本检查语料结构；使用 `--case` 和 `--output` 时，还检查指定字符串的保留、删除与禁用。它不会运行模型或判断 `behavior_checks` 是否满足。需另看实际改写，对照这些要求评价材料、推理和表达；主观风格是否合适仍由人判断。

`natural-unmarked-*` 用完整段落检查未被点名的搭配问题、改稿中保留句的漏检、正常抽象表达和技术关系的保留，以及连续正文生成。运行这类行为测试时，只向写作执行者提供 `request`、`source` 和 skill；用例标题、检查项与预期改法留给评审。评审应读实际文本，核对事实与关系，不以修改说明或命中词数代替判断。对比版本时使用同一组输入、独立上下文，并隐去版本身份；少量样本用于发现具体失误，不能当作稳定通过率。

`same-material-*` 用同一份材料分别委托撰写答复、独立讨论稿和 HTML。每次只给执行者该题的请求、材料和技能。评阅者先凭读者能看到的成品复述结论、理由及条件，再与材料核对，尤其留意哪个原因在变成正式文稿后消失了。另用 `first-draft-no-dialogue` 检查无人追问时能否讲清，用 `familiar-options-decision` 检查短简报是否被过度展开。

验证独立审读时，写作者先提交初稿。另一个 Agent 只拿初稿和审读要求，在副本中直接改正文。比较初稿与实际交付稿时，核对病句、指代和动作衔接是否修好，再用原材料检查审读有没有改坏事实、行动或人物口吻。

多轮行为对照应保留修改前的完整有效文件，包括相关未提交改动。向写作执行者只提供任务、原材料和对应 skill；使用不透露诊断的用例编号，未来反馈逐轮发送。修改前后在独立上下文中采用相同的可见模型设置，每个多轮任务在自己的会话中继续。评审阅读原材料与实际各轮输出，隐去版本身份，分别记录具体收益、退化和未确认项。结构与字符串校验另行报告；样本未实际执行就标为未执行，不能根据用例条目数推算通过次数。

## 安装

```bash
mkdir -p ~/.codex/skills
git clone https://github.com/zhongky1995/debug-aiwriting.git ~/.codex/skills/debug-aiwriting
```

`debug-aiwriting` 是 Codex 使用的 skill 名称，`Debug AI Writing` 是展示名称。

### 更新与核对实际使用版本

先确认 Codex 当前提供的 skill 路径，并查看该目录的实际文件。Git 提交号只表示已提交版本；工作区里的有效修改也可能正在被调用。目录为符号链接时，先确认链接指向，再判断源码与安装目录是否相同。

若安装目录本身就是 Git 工作目录，可在该目录中查看：

```bash
git status --short
git branch --show-current
git log -1 --format='%H %s'
git fetch origin
git diff origin/main -- SKILL.md references agents scripts evals
```

工作区干净、更新分支和远端确认正确后，可用 `git pull --ff-only` 更新。有未提交修改、独立分支或复制安装时，先保留当前有效文件，再比较和合并需要的改动；不要直接重置目录或整目录覆盖。`local/` 中的个人口吻文件也应保留。

核对某个实际文件是否与远端一致，可以比较下列两个结果；其他被修改的参考文件采用同样方法：

```bash
git hash-object SKILL.md
git rev-parse origin/main:SKILL.md
```

若采用独立复制安装，分别对源码和安装目录中的 `SKILL.md`、本次变更的参考文件计算 `shasum -a 256`，逐文件比较后同步；相同文件无需覆盖，存在本地差异的文件先合并。更新后从实际安装路径读回这些文件并核对校验值。源码与安装共用一个目录时无需再次复制。

这些检查用于安装、更新和排查。日常成稿不需要附路径、版本或检查报告。


## 自定义个人口吻

需要长期使用自己的表达习惯时，新建：

```text
local/personal-voice-profile.md
```

结构可参考 `references/personal-voice-profile-example.md`。`local/` 已加入忽略列表，不会随普通提交上传。

## 目录

```text
debug-aiwriting/
├── SKILL.md
├── agents/openai.yaml
├── evals/
│   └── behavior_cases.json
├── scripts/
│   ├── audit_surfaces.py
│   ├── test_audit_surfaces.py
│   ├── audit_ugc_scripts.py
│   ├── test_audit_ugc_scripts.py
│   ├── validate_behavior_cases.py
│   └── test_validate_behavior_cases.py
└── references/
    ├── core-quality-gates.md
    ├── trace-patterns.json
    ├── rewrite-playbook.md
    ├── client-proposal-playbook.md
    ├── client-deck-narrative-gate.md
    ├── marketing-strategy-register.md
    ├── whitepaper-case-register.md
    ├── executive-report-register.md
    ├── internal-ops-register.md
    ├── fiction-narrative-register.md
    ├── ugc-persona-script-register.md
    ├── reference-style-calibration.md
    ├── creative-ideation-filter.md
    ├── large-document-coverage.md
    ├── external-facing-check.md
    ├── correction-propagation.md
    └── personal-voice-profile-example.md
```

## 参考与致谢

表层痕迹目录参考了 [op7418/humanizer-zh](https://github.com/op7418/humanizer-zh)、[blader/humanizer](https://github.com/blader/humanizer) 和 [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) 的问题分类；材料充足度、段落推进和自然中文形状检查参考了 [KKKKhazix/human-writing](https://github.com/KKKKhazix/human-writing) 的公开思路，并按多场景改写需求重新实现。`debug-aiwriting` 不采用“默认增加第一人称、幽默、混乱感”的做法，也不会为了具体而补写原稿没有的事实；同时不采用全局禁用冒号、破折号、转折句式或专业术语的规则。

## License

MIT
