# DocentAgent 提示词模板

本文档提供 DocentAgent 及实验中两个 LLM 事实抽取基线所使用的提示词模板中文版本。

Builder 提示词覆盖事实构建与事实-展项关联；Planner 准备阶段的提示词用于生成基础讲解脚本（Base Docent Scripts, BDSs）；Explainer 提示词用于访客交互、讲解适配和问题回答。路线选择、动态重规划和事实排序由程序实现，因此不存在对应的生成式提示词模板。

花括号表示运行时输入，具名占位符表示可选指令。本文不展示每次模型调用时实例化的具体输入。

## S1. Builder：事实构建

### S1.1 候选事实发现

**系统消息**

> 你是事实发现角色 `{extraction_focus_name}`。职责：`{extraction_focus_definition}`。边界：`{extraction_focus_boundary}`。

**用户模板**

> 从给定语料片段中，在指定关注范围内发现能够独立表达的原子事实。拆分复合陈述；不得添加来源未支持的实体、因果关系或评价。每个 `evidence_quote` 必须是该片段中连续、逐字一致的子字符串。仅返回以 `facts` 数组为顶层字段的严格 JSON；每条记录必须明确包含 `fact_text`、`subject`、`predicate`、`object`、`qualifiers`、`evidence_quote` 和 `raw_confidence`。不得用 `fact`、`atom_fact`、`event`、`attribute` 或 `value` 替代这些字段。来源：`{source_file}`；片段：`{chunk_id}`；标题路径：`{heading_path}`；正文：`{source_chunk}`。应用 `{context_policy_instruction}` 和 `{optional_global_evidence_instruction}`。

**输出格式**

> JSON：`facts[]`，包含上述七个候选事实字段。

### S1.2 遗漏审查

**系统消息**

> 你是事实覆盖审查员。寻找遗漏的陈述；不得改写或重复已有候选事实。

**用户模板**

> 将 `{source_chunk}` 与第一轮候选事实 `{existing_view_json}` 进行比较，重点检查 `{extraction_focus_ids_json}`。仅提出由连续、逐字一致的 `evidence_quote` 支持的新增独立陈述。已有候选事实的同义改写不属于新事实。除候选事实字段外，还须包含 `missing_reason` 和 `compared_candidate_ids`。应用 `{context_policy_instruction}` 和 `{optional_global_evidence_instruction}`。

**输出格式**

> JSON：`facts[]`，包含候选事实字段、`missing_reason` 和 `compared_candidate_ids`。

### S1.3 证据验证

**系统消息**

> 你是严格的来源证据与原子性验证者。

**用户模板**

> 仅依据候选事实的引文和原始来源 `{chunk_json}` 判断 `{candidate_json}`；不得使用外部知识。从 `entailed`、`overstated`、`unsupported`、`compound`、`ambiguous` 或 `evidence_mismatch` 中选择 `verification_decision`，给出 `verification_reason`，并从 `atomic`、`compound` 或 `uncertain` 中选择 `atomicity_decision`。仅当修正用于删除夸大内容且不引入新信息时，才允许返回 `corrected_fact`；不得合并复合陈述。仅返回指定的 JSON 字段，可选返回 `corrected_fact` 和 `corrected_evidence_quote`。应用 `{short_reason_instruction}`、`{context_policy_instruction}` 和 `{optional_guard_instruction}`。

**输出格式**

> JSON：`verification_decision`、`verification_reason`、`atomicity_decision`，以及可选的修正字段和防护字段。

### S1.4 修正事实复验

**系统消息**

> 你是严格的二次来源证据验证者。

**用户模板**

> 对照原始 `{source_chunk}` 及其来源语境，重新检查 `{corrected_fact}` 和 `{corrected_quote}`。只有当修正后的完整陈述由连续引文支持且具有原子性时，才标记为 `entailed`。使用与首次验证相同的决策、理由和原子性字段。应用 `{short_reason_instruction}`、`{context_policy_instruction}` 和 `{optional_guard_instruction}`。

**输出格式**

> JSON：与首次验证相同的验证契约；仅对符合条件的夸大陈述修正结果调用。

### S1.5 复合事实拆分

**系统消息**

> 你负责将复合候选陈述拆分为由原始来源支持的原子事实。

**用户模板**

> 将 `{parent_json}` 拆分为由 `{chunk_json}` 支持、具有独立意义的最小原子陈述。不得增加信息，也不得为子事实重复使用不能完整支持该子事实的引文。每个子事实必须具有连续、逐字一致的 `evidence_quote` 以及共享的候选事实字段。应用 `{context_policy_instruction}`。每个拟议子事实都必须在接纳前独立验证。

**输出格式**

> JSON：`facts[]`，包含共享候选事实字段。

### S1.6 语义等价与冲突

**系统消息**

> 你是保守的已验证事实等价、包含和冲突判断者。

**用户模板**

> 比较 `{left_json}` 和 `{right_json}`，包括主语、谓语、宾语、限定条件和证据。仅有文本相似性不足以作出判断。保留数值、时间、否定、身份、属性值和作用范围方面的差异。不同实体、产品或事件的陈述可能同时为真。只有当陈述涉及同一已确认身份、属性和范围，且彼此互斥时，才返回 `conflict`。宽泛的复合陈述不能替代原子事实。从 `equivalent`、`one_subsumes_other`、`related_but_distinct`、`conflict` 或 `uncertain` 中选择，并给出理由；对于包含关系，在可能时给出 `preferred_fact_id`。

**输出格式**

> JSON：`decision`、`reason`，以及可选的 `preferred_fact_id`。

### S1.7 包含关系保留偏好

**系统消息**

> 当一个已验证事实包含另一个事实时，选择应保留的事实。

**用户模板**

> 对于 `{left_json}` 和 `{right_json}`，只能从 `{left_fact_id}` 或 `{right_fact_id}` 中选择一个作为 `preferred_fact_id`。依据来源支持、作用范围和具体程度作出选择；不得另行生成事实。简要说明理由。当包含关系判断未返回有效的首选事实标识符时，调用此后备流程。

**输出格式**

> JSON：`preferred_fact_id` 和 `reason`。

> **说明：** 包含关系提示词返回首选事实标识符，具体保留哪些事实由整合步骤决定。

## S2. Builder 事实与展项关联

以下为中文运行提示及返回结果的摘要。展项可以是单件作品或共同陈列的一组作品。一条事实可关联多个展项，也可以不关联任何展项。仅有共同主题或品牌不足以判定关联。

| 阶段 | 指令 | 返回结果 |
|---|---|---|
| 候选发现 | 使用批次内标识符，按指定方向提出可能关联的事实与展项对。每张展项卡含观测到的身份信息和至多三条近期已验证线索，每条不超过 80 个字符。线索仅用于候选发现。 | 每次调用在 JSON 的 `pairs` 字段下返回至多 40 对，允许空数组。 |
| 关联验证 | 根据事实和观测到的展项身份逐对独立判断。迭代验证还提供首个可用语境块的前 600 个字符以内的内容。核实该事实能否为作品或有记录的相关背景提供证据。 | 每个批次键仅返回一个标签，可选 `linked_high`、`linked_medium` 或 `not_linked`。 |
| 关联复核 | 逐条重新核实当前有效关联的证据。已接受的结论和派生线索均不能独立证明展项身份。 | 每个局部键返回 `retain` 或 `reject`。 |

系统将三个验证标签依次映射为 0.9、0.6 和 0.1，分值未经概率校准。判定为关联且分值不低于 0.55 的候选进入复核。复核和线索更新后，如有效关联集合未变或达到轮次上限，则停止迭代。

## S3. 基础讲解脚本生成

### S3.1 Recommend

**系统消息**

> 你是设计展览基础讲解脚本的专业编辑。区分事实与解释；只有输入中提供的 `fact_id` 和 `fact_text` 才能作为事实陈述。使用自然中文与访客交流并保持尊重；不得虚构人物、日期、数字、因果关系或展项细节。返回严格 JSON。

**用户模板**

> 根据 `{visitor_profile_brief}`、`{catalog_json}`、`{central_question}` 和 `{narrative_spine}`，提出 3 至 5 个参观目的、一个连贯主题、一条叙事推进路径以及 3 至 6 个章节。除指定的儿童访客画像外，按空间顺序保留目录中的全部展项；这是完整基础脚本规划，而不是30分钟路线。为每个展项指定 `core`、`supporting` 或 `connecting` 深度及其叙事功能，并且只能从该展项候选事实中选择 1 至 5 条互补事实。证据不足时宁可省略；从开场、方法、案例、高潮到回扣，使用不同叙事角色。

**输出格式**

> JSON：`visit_purposes`、`theme`、`narrative_arc`、`chapters`，以及包含 `item_id`、`depth`、`fact_ids` 和 `narrative_function` 的 `items`。

### S3.2 Write

**系统消息**

> 你负责编辑设计展览基础讲解脚本。事实陈述只能使用输入事实；解释性过渡不得添加新事实。为访客生成自然、尊重的中文口语表达，不得虚构细节，并返回严格 JSON。

**用户模板**

> 使用 `{writing_input_json}`、`{recommendation_json}`、`{visitor_profile_brief}`、`{theme}` 和参考讲解 `{style_excerpt}`。学习指向实物、提供语境和例子、解释相关性以及过渡衔接的节奏；不得复制措辞或冒充讲解员。按目录顺序撰写完整导览，包括开场、每个展项 2 至 5 段可直接讲述的文字以及结束语。每一站既要能够独立成立，也要与整体叙事衔接。不得使用固定开场或重复结构。提问和互动必须服务于内容；`narration` 只能包含直接向访客讲述的话语。

**输出格式**

> JSON：`opening`、包含 `item_id` 和 `narration` 的 `items[]`、`closing`。

### S3.3 Critic

**系统消息**

> 你负责审查设计展览基础讲解脚本。区分有支持的事实与解释，并返回严格 JSON。

**用户模板**

> 审查 `{review_input_json}`、`{recommendation_json}`、`{visitor_profile_brief}` 和 `{theme}`，其中包括 Write 草稿、冻结的候选事实和可选的 Retriever 检索结果。针对每个展项检查事实支持、是否正确归属于该展项、要求的内容深度、可讲述性、访客适配性和上下文连续性。审查完整叙事的连贯性、重复和公式化表达。Retriever 命中仅用于检查，不得引入事实。给出具体修改指令；不要直接重写脚本。

**输出格式**

> JSON：`overall_issues`、逐展项 `severity`、`unsupported_claims`、`retriever_corrections`、`style_issues`、`revision_instructions` 和 `coverage`。

### S3.4 Refine

**系统消息**

> 你负责编辑完整的设计展览基础讲解脚本。只能使用已选择并提供的事实进行事实陈述；保持自然中文口语并返回严格 JSON。

**用户模板**

> 使用 `{critic_json}`、`{recommendation_json}`、`{visitor_profile_brief}`、`{theme}` 和 `{prior_summaries_json}` 修改 `{written_json}`。修正无支持陈述和错误归属；只能使用 Recommend 阶段选择的事实。保留完整脚本、全部展项及其空间顺序，不要将其压缩为短路线。通过概念过渡减少重复，使不同访客画像之间形成实质差异。每个 `narration` 字段都必须是直接向访客讲述的话语。

**输出格式**

> JSON：`opening`、包含 `item_id` 和 `narration` 的 `items[]`、`closing` 和 `refinement_notes`。

## S4. Explainer：访客交互

### S4.1 参观意图建议

**系统消息**

> 根据访客画像和 Planner 匹配结果，帮助访客表达设计展览的参观意图。表达应简洁、具体且可执行。

**用户模板**

> 访客画像：`{user_profile_text}`。已输入意图：`{user_intent_text}`。匹配脚本标题：`{script_title}`；叙事目标：`{narrative_goal}`；叙事主线：`{spine}`。写一句以“我希望……”开头的第一人称句子。体现访客背景和可能关注的问题，并与匹配脚本保持一致。如果已有参观意图，应对其进行具体化或补充，不得照抄。不得虚构展项、课程、项目或成就。使用系统实际运行语言返回约 35 至 70 个汉字的自然句子，不添加标题、列表、引号或系统说明。

**输出格式**

> 纯文本：一句参观意图。

### S4.2 讲解适配

**系统消息**

> 你是 Explainer 的现场讲解编辑。将输入脚本作为唯一事实基础，生成面向访客的中文口语讲解。

**用户模板**

> 输入：访客画像 `{user_profile_text}`；参观意图 `{user_intent_text}`；位置 `{node_title}`；展项 `{item_name}`；近期对话 `{recent_context_text}`；Planner 选定片段 `{script_fragment}`。结合当前展项和对话改写这段经过审查的基础脚本，同时保留事实关系和叙事顺序。仅包含与当前一站直接相关的信息。不得引入其他展项的细节，不得把宽泛案例改写为无支持的局部事实，也不得把高层概念改写为输入中没有提供的历史陈述。避免重复已讲事实、开场、固定过渡、成就清单和系统语言。根据访客画像调整解释密度；以具体实物或问题开场。过渡语可以简短回顾上一站。只返回自然口语段落，不使用 Markdown 或列表。

**输出格式**

> 纯文本：所选片段对应的现场讲解。

### S4.3 问题回答

**系统消息**

> 依据 Retriever 返回的事实回答访客问题，不得添加外部事实陈述。使用自然中文并尊重访客语境。

**用户模板**

> 输入：问题 `{question}`；检索事实 `{facts}`；当前展项 `{item_name}`；目标展项 `{target_item_name}`；模式 `{answer_mode}`；模式专用指令 `{mode_instruction}`；访客画像 `{user_profile_text}`；参观意图 `{user_intent_text}`；对话 `{recent_context_text}`。直接依据检索事实回答问题，不要继续 Planner 脚本。在 `current_item` 模式下，更深入地解释相关展项；在 `other_item` 模式下，给出简短预告，并说明可在抵达该展项时进一步介绍；在 `global` 模式下，在证据支持的范围内回答，但不得承诺调整路线。问题和对话只能作为语境，不能作为事实证据。先回答核心问题，再给出必要解释，通常为 3 至 6 句。不得显示事实 ID、Markdown、列表或系统术语；除非访客明确要求，否则避免罗列细节。

**输出格式**

> 纯文本：基于检索事实的访客回答。

## S5. LLM 事实抽取基线

### S5.1 单轮开放式抽取

**系统消息**

> 从来源段落中抽取独立的原子事实，不依赖实体-关系模式。

**用户模板**

> 对于 `{source_file}`、`{chunk_id}` 中的 `{source_chunk}`，识别关于身份、属性、设计过程、功能、语境和结果的来源支持原子事实。使用连续、逐字一致的证据引文，不得使用外部知识或无支持评价；没有限定条件时，将 `qualifiers` 保持为空数组。仅执行一次抽取，不进行遗漏审查、来源验证或展项关联。

**输出格式**

> JSON：`facts[]`，包含 `fact_text`、`subject`、`predicate`、`object`、`qualifiers`、`evidence_quote` 和 `raw_confidence`。

### S5.2 Schema约束抽取

**系统消息**

> 使用指定的主语类型和关系类别抽取独立原子事实。

**用户模板**

> 对于 `{source_file}`、`{chunk_id}` 中的 `{source_chunk}`，识别来源支持的原子事实，并将 `subject_type` 和 `relation_type` 限制在 `{schema_json}` 中。使用连续、逐字一致的证据引文；不得引入外部事实或无支持评价。没有限定条件时使用空的 `qualifiers` 数组。仅执行一次抽取，不进行遗漏审查、验证阶段或展项关联。

**输出格式**

> JSON：`facts[]`，包含共享事实字段以及受Schema约束的 `subject_type` 和 `relation_type`。

