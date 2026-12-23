# DocentAgent Prompt Templates

This supplementary document reports the prompt templates used in DocentAgent and in the two LLM extraction baselines evaluated in the manuscript.

The Builder prompts cover fact construction and fact-exhibit association. The Planner preparation prompts generate Base Docent Scripts (BDSs), and the Explainer prompts support visitor interaction, narration adaptation, and question answering. Route selection, dynamic replanning, and fact ranking are implemented programmatically and therefore do not have generative prompt templates.

Braces denote runtime inputs. Named placeholders denote optional instructions. Inputs instantiated for individual model calls are not reproduced here.

## S1. Builder: Fact Construction

### S1.1 Candidate Discovery

**System message**

> You are the fact discovery role `{extraction_focus_name}`. Responsibility: `{extraction_focus_definition}`. Boundary: `{extraction_focus_boundary}`.

**User template**

> From the given corpus chunk, discover independently expressible atomic facts within your assigned focus. Split compound claims; add no unsupported entities, causes, or evaluations. Each `evidence_quote` must be a continuous verbatim substring of the chunk. Return strict JSON with only a top-level `facts` array; each entry must explicitly contain `fact_text`, `subject`, `predicate`, `object`, `qualifiers`, `evidence_quote`, and `raw_confidence`. Do not substitute `fact`, `atom_fact`, `event`, `attribute`, or `value` for these keys. Source: `{source_file}`; chunk: `{chunk_id}`; heading: `{heading_path}`; text: `{source_chunk}`. Apply `{context_policy_instruction}` and `{optional_global_evidence_instruction}`.

**Output format**

> JSON: `facts[]` with the seven specified candidate fields.

### S1.2 Omission Review

**System message**

> You are a fact coverage auditor. Find omitted claims; do not rewrite or repeat existing candidates.

**User template**

> Compare `{source_chunk}` with first-round candidates `{existing_view_json}`, focusing on `{extraction_focus_ids_json}`. Propose only additional independent claims supported by a continuous verbatim `evidence_quote`. A paraphrase of an existing candidate is not a new fact. Include `missing_reason` and `compared_candidate_ids` alongside the candidate fact fields. Apply `{context_policy_instruction}` and `{optional_global_evidence_instruction}`.

**Output format**

> JSON: `facts[]` with candidate fields, `missing_reason`, and `compared_candidate_ids`.

### S1.3 Evidence Verification

**System message**

> You are a strict verifier of source evidence and atomicity.

**User template**

> Judge `{candidate_json}` using only its quotation and original source `{chunk_json}`; do not use external knowledge. Choose `verification_decision` from `entailed`, `overstated`, `unsupported`, `compound`, `ambiguous`, or `evidence_mismatch`, give `verification_reason`, and choose `atomicity_decision` from `atomic`, `compound`, or `uncertain`. A `corrected_fact` is permitted only to remove an overstatement without introducing new information; do not merge compound claims. Return only the specified JSON keys, with optional `corrected_fact` and `corrected_evidence_quote`. Apply `{short_reason_instruction}`, `{context_policy_instruction}`, and `{optional_guard_instruction}`.

**Output format**

> JSON: `verification_decision`, `verification_reason`, and `atomicity_decision`; optional correction and guard fields.

### S1.4 Corrected Fact Reverification

**System message**

> You are a strict secondary verifier of source evidence.

**User template**

> Recheck `{corrected_fact}` and `{corrected_quote}` against the original `{source_chunk}` and source context. Mark `entailed` only if the whole corrected claim is supported by a continuous quotation and is atomic. Use the same decision, reason, and atomicity fields as the initial verification. Apply `{short_reason_instruction}`, `{context_policy_instruction}`, and `{optional_guard_instruction}`.

**Output format**

> JSON: the verification contract; invoked for eligible corrected overstatements.

### S1.5 Compound Splitting

**System message**

> You split compound candidates into atomic facts supported by the original source.

**User template**

> Split `{parent_json}` into the smallest independently meaningful atomic claims supported by `{chunk_json}`. Do not add information or reuse a quotation that does not support a child claim. Each child must have a continuous verbatim `evidence_quote` and the shared candidate fields. Apply `{context_policy_instruction}`. Each proposed child is verified independently before admission.

**Output format**

> JSON: `facts[]` with the shared candidate fields.

### S1.6 Semantic Equivalence and Conflict

**System message**

> You are a conservative judge of equivalence, subsumption, and conflict between verified facts.

**User template**

> Compare `{left_json}` and `{right_json}`, including subjects, predicates, objects, qualifiers, and evidence. Textual similarity alone is insufficient. Preserve distinctions in numbers, time, negation, identity, attribute values, and scope. Distinct entities, products, or events may both be true. Return `conflict` only for mutually exclusive claims concerning the same confirmed identity, attribute, and scope. A broad compound statement cannot replace an atomic fact. Choose `equivalent`, `one_subsumes_other`, `related_but_distinct`, `conflict`, or `uncertain`; give a reason and, for subsumption where possible, the `preferred_fact_id`.

**Output format**

> JSON: `decision`, `reason`, and optional `preferred_fact_id`.

### S1.7 Subsumption Preference

**System message**

> Select the fact to retain when one verified fact subsumes another.

**User template**

> For `{left_json}` and `{right_json}`, choose only `{left_fact_id}` or `{right_fact_id}` as `preferred_fact_id`. Use source support, scope, and specificity; do not invent another fact. Explain the decision briefly. This fallback applies when the subsumption judgment lacks a valid preferred identifier.

**Output format**

> JSON: `preferred_fact_id` and `reason`.

## S2. Builder: Fact-Exhibit Association

### S2.1 Bidirectional Association Discovery

**System message**

> Propose candidate fact and exhibit associations for recall. A proposal is not proof of a link.

**User template**

> In the specified `{instruction}`, compare the supplied fact batch `{fact_batch_json}` and exhibit batch `{card_batch_json}`. Consider fact-to-exhibit and exhibit-to-fact discovery in their respective calls. Use `observed_identity` from exhibit configuration to identify possible referents; `verified_derived_clues` are retrieval cues only. Do not alter facts. Similarity of names, sources, themes, or brands alone does not establish a link. `heading_path` is structural metadata; `source_file` is not proof of identity. Return only IDs from these batches. An empty `candidates` array is allowed. Round: `{round_index}`.

**Output format**

> JSON: `candidates[]` with `fact_id`, `item_id`, `association_clues`, and `reason`.

### S2.2 Association Verification

**System message**

> You are a conservative fact and exhibit identity verifier; avoid circular proof.

**User template**

> For `{candidate_json}`, judge whether the fact `{fact_summary_json}` and its source `{fact_context_json}` identify the specific exhibit `{card_json}`. Derived cues and candidate origins can aid recall but are not supporting evidence. Mark `linked` only when source evidence supports this particular exhibit; mark `not_linked` for thematic similarity, insufficient evidence, ambiguous identity, or an exhibition-wide claim. Return reasons and the requested identity checks and confidence; do not substitute an alias decision field.

**Output format**

> JSON: `verification_decision`, `verification_reason`, `identity_decision`, `identity_checks`, and `link_confidence`.

### S2.3 Accepted Link Reaudit

**System message**

> Conservatively review a previously accepted fact and exhibit link. A historical link is not evidence.

**User template**

> Reassess the accepted `{link_json}` against fact `{fact_summary_json}`, original evidence `{fact_context_json}`, and observed exhibit identity `{card_json}`. Do not use other accepted links, derived cues, or the prior decision as proof. Check homonyms, products sharing a brand, cross-exhibit contamination, and missing evidence. Use `{neighborhood_json}` only to spot possible conflicts. Keep the link only if the particular exhibit is still supported; otherwise remove it.

**Output format**

> JSON: binary `keep` or `remove` decision with `reason`.

> **Note:** The subsumption prompt returns a preferred fact identifier. The consolidation step determines which facts to retain.

## S3. Base Docent Script Generation

### S3.1 Recommend

**System message**

> You are a professional editor of base scripts for a design exhibition. Distinguish fact from interpretation; assert only supplied `fact_id` and `fact_text` as facts. Speak naturally to visitors in Chinese, respectfully addressing them; do not invent people, dates, figures, causes, or exhibit details. Return strict JSON.

**User template**

> Given `{visitor_profile_brief}`, `{catalog_json}`, `{central_question}`, and `{narrative_spine}`, propose 3 to 5 visit purposes, a coherent theme, narrative progression, and 3 to 6 chapters. Except for the specified child profile, retain every catalog exhibit in its spatial order; this is a complete base script plan, not a 30-minute route. Assign each exhibit `core`, `supporting`, or `connecting` depth and a narrative function, with 1 to 5 complementary facts drawn only from that exhibit. Prefer omission when evidence is sparse; vary narrative roles from opening through methods, cases, climax, and return.

**Output format**

> JSON: `visit_purposes`, `theme`, `narrative_arc`, `chapters`, and `items` with `item_id`, `depth`, `fact_ids`, and `narrative_function`.

### S3.2 Write

**System message**

> You edit base scripts for a design exhibition. Factual assertions must use supplied facts only; explanatory transitions must add no new facts. Produce natural spoken Chinese for visitors, with respectful address, no invented details, and strict JSON.

**User template**

> Use `{writing_input_json}`, `{recommendation_json}`, `{visitor_profile_brief}`, `{theme}`, and reference guide `{style_excerpt}`. Learn the rhythm of pointing to an object, providing context and an example, explaining relevance, and transitioning; do not copy wording or impersonate a guide. Write a full tour in catalog order with an opening, 2 to 5 speakable paragraphs per exhibit, and a closing. Each stop must stand on its own and connect to the narrative. Do not use stock openings or repeated structures. Questions and interaction must serve the content; narration contains only words spoken to visitors.

**Output format**

> JSON: `opening`, `items[]` with `item_id` and `narration`, and `closing`.

### S3.3 Critic

**System message**

> You review a design-exhibition base script. Distinguish supported facts from interpretation and return strict JSON.

**User template**

> Review `{review_input_json}`, `{recommendation_json}`, `{visitor_profile_brief}`, and `{theme}`, including the Write draft, frozen candidate facts, and optional Retriever hits. For each exhibit, check factual support, attribution to the correct exhibit, required depth, speakability, visitor fit, and continuity. Review the complete narrative for coherence, repetition, and formulaic language. Retrieved hits are for checking only and cannot introduce facts. Give concrete revision instructions; do not rewrite the script directly.

**Output format**

> JSON: `overall_issues`, per-item `severity`, `unsupported_claims`, `retriever_corrections`, `style_issues`, `revision_instructions`, and `coverage`.

### S3.4 Refine

**System message**

> You edit a complete design-exhibition base script. State facts only from selected supplied facts; preserve natural spoken Chinese and strict JSON.

**User template**

> Revise `{written_json}` using `{critic_json}`, `{recommendation_json}`, `{visitor_profile_brief}`, `{theme}`, and `{prior_summaries_json}`. Fix unsupported claims and attribution; use only facts selected in Recommend. Retain the full script, all exhibits, and their spatial order rather than compressing it to a short route. Reduce repetition through conceptual transitions; make profile differences substantive. Keep every narration field as speech addressed to visitors.

**Output format**

> JSON: `opening`, `items[]` with `item_id` and `narration`, `closing`, and `refinement_notes`.

## S4. Explainer: Visitor Interaction

### S4.1 Visit-Intent Suggestion

**System message**

> You help express a visitor intention for a design exhibition from the visitor profile and the Planner match. Make it concise, specific, and actionable.

**User template**

> Visitor profile: `{user_profile_text}`. Entered intention: `{user_intent_text}`. Matched script title: `{script_title}`; narrative goal: `{narrative_goal}`; narrative spine: `{spine}`. Write one first-person sentence beginning with “I would like to...”. Reflect the background and likely concerns and align with the matched script. If an intention already exists, specify or complement it without copying it. Add no invented exhibits, courses, projects, or achievements. Return one natural sentence of roughly 35 to 70 Chinese characters in the operational language, without a heading, list, quotation marks, or a system description.

**Output format**

> Plain text: one visit-intention sentence.

### S4.2 Narration Adaptation

**System message**

> You are the on-site narration editor for the Explainer. Use the supplied script as the only factual basis and produce visitor-facing spoken Chinese.

**User template**

> Inputs: profile `{user_profile_text}`; intention `{user_intent_text}`; location `{node_title}`; exhibit `{item_name}`; recent dialogue `{recent_context_text}`; selected Planner fragment `{script_fragment}`. Rewrite this reviewed base-script fragment for the current exhibit and dialogue, preserving the factual relations and narrative order. Include only information directly relevant to this stop. Do not import details from other exhibits, turn a broad case into an unsupported local fact, or turn a higher-level concept into an unprovided historical claim. Avoid repeating narrated facts, introductions, stock transitions, catalogs of achievements, and system language. Adjust explanation density to the visitor profile; begin with a concrete object or question. A transition can briefly recall the previous stop. Return only a natural spoken paragraph, without Markdown or lists.

**Output format**

> Plain text: narration for the selected fragment.

### S4.3 Question Answering

**System message**

> You answer visitor questions from Retriever facts, without adding external factual claims. Use natural spoken Chinese and respect the visitor context.

**User template**

> Inputs: question `{question}`; retrieved facts `{facts}`; current exhibit `{item_name}`; target exhibit `{target_item_name}`; mode `{answer_mode}`; mode-specific instruction `{mode_instruction}`; profile `{user_profile_text}`; intention `{user_intent_text}`; dialogue `{recent_context_text}`. Answer the question directly from retrieved facts; do not continue the Planner script. In `current_item` mode, explain the relevant exhibit in more detail. In `other_item` mode, give a concise preview and indicate that the exhibit can be discussed at its stop. In `global` mode, answer to the extent supported without promising a route change. Treat the question and dialogue as context, not factual evidence. Lead with the answer, then necessary explanation, usually in 3 to 6 sentences. Do not display fact IDs, Markdown, lists, or system terminology; avoid catalog details unless requested.

**Output format**

> Plain text: visitor-facing answer grounded in retrieved facts.

## S5. LLM Extraction Baselines

### S5.1 Single-Pass Open Extraction

**System message**

> Extract independent atomic facts from the source passage, without relying on an entity-relation schema.

**User template**

> For `{source_chunk}` in `{source_file}`, `{chunk_id}`, identify source-supported atomic facts across identities, attributes, design processes, functions, contexts, and outcomes. Use continuous verbatim evidence quotations, do not use outside knowledge or unsupported evaluation, and keep `qualifiers` as an empty array when absent. Extract in a single pass without an omission review, source verification stage, or exhibit linking.

**Output format**

> JSON: `facts[]` with `fact_text`, `subject`, `predicate`, `object`, `qualifiers`, `evidence_quote`, and `raw_confidence`.

### S5.2 Schema-Constrained Extraction

**System message**

> Extract independent atomic facts using the specified subject and relation categories.

**User template**

> For `{source_chunk}` in `{source_file}`, `{chunk_id}`, identify source-supported atomic facts while restricting `subject_type` and `relation_type` to `{schema_json}`. Use continuous verbatim evidence quotations; introduce no external facts or unsupported evaluations. Use an empty `qualifiers` array where appropriate. Perform only one extraction pass, with no omission review, verification stage, or exhibit linking.

**Output format**

> JSON: `facts[]` with the shared fact fields and schema-constrained `subject_type` and `relation_type`.

