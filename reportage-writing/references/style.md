# Style Reference

Use this reference when a report draft needs style cleanup, Chinese prose repair, tone cleanup, or diagnosis of wording-level and paragraph-level failure patterns. Keep the guidance domain-agnostic. Specific names, tools, products, datasets, or business concepts should come from the user's source material, not from this reference.

## Table Of Contents

- [Stage Status](#stage-status)
- [Style Discipline](#style-discipline)
- [Typical Failure Patterns](#typical-failure-patterns)
- [Style Repair](#style-repair)

## Stage Status

When `update_plan` is available and allowed, mark `style` as in progress before diagnosing prose. Mark it complete after checking for oral phrasing, translationese, list-heavy prose, loose terminology, exposed writing process, and formatting that hides weak sentences.

If a style issue is actually a structure issue, return to `intake/shape` or `drafting` instead of polishing locally.

## Style Discipline

Use formal, clear, restrained report prose. A conclusion may be direct, but it must be carried by records, facts, examples, numbers, files, decisions, or consequences.

For Chinese drafts, explicitly check for `口语化`, `欧化`, `报菜名`, exposed `写作过程`, and loose `术语`.

Prefer:

- direct claims followed by concrete material;
- short connective sentences with explicit subjects;
- terms that clarify the material, not terms that replace it;
- transitions that name the real relationship between events, systems, and consequences instead of the writer's internal analysis;
- lists only when they show hierarchy, comparison, sequence, or selection.

Avoid:

- oral phrasing, such as `很直接`, `往前走`, `告诉系统`, `这个东西`, `玩`, or `不只看谁`;
- translationese and unnecessary pronouns, such as `这种可验证性有关`, `这一点`, or `这些结果说明`;
- mechanical contrast slogans, especially `不是……而是……`;
- long parallel strings that merely name fields, examples, tasks, criteria, channels, tools, or materials instead of moving the narrative;
- abstract capability strings that replace narrative movement with a row of impressive verbs;
- high-level concepts that sound ambitious but have no visible role in the sentence;
- inflated abstractions, empty superlatives, or unexplained technical terms.

If a term is necessary, anchor it immediately in the source material: a record, event, artifact, metric, quote, interface, table, decision, or observed consequence. If a term is broad or metaphorical, state what it verifies, carries, decides, routes, coordinates, evaluates, or improves.

## Typical Failure Patterns

Watch for these recurring failures, especially in business, technical, research, evaluation, and decision-support reports:

- **Field-name replacement is not rewriting**: replacing internal fields with smoother phrases still leaves a field list. First explain the scene, action, decision, or consequence in reader-facing language; mention records only after the action is clear.
- **Do not use long parallel strings as proof**: strings of topics, criteria, channels, resources, tool names, or workflow stages read like inventory unless they show sequence, choice, state change, or causality.
- **Lists can hide inside questions, actions, and capabilities**: a sentence can still be list-heavy when it asks several parallel questions, stacks several verbs, or names several capabilities without a causal movement. Compress those strings into a clear judgment chain or state change.
- **Do not let tools explain themselves**: tool names, platform names, workflow names, internal systems, or table names need a functional role in the sentence. Explain what the tool or system does in the chain before naming it or immediately after naming it.
- **Avoid analysis-tone bridges**: phrases like `对后续 X 来说`, `能把为什么某版本被选中落到...`, or `不只是...而是...` expose the writer's reasoning. Replace them with records, actions, destinations, and consequences.
- **Avoid material-first writing**: starting from a screenshot, metric, field, table, or tool name often produces exhibit captions instead of report prose. Start from the event or decision; use the material to make that movement inspectable.
- **Do not let formatting carry weak prose**: bold text and backticks help scanning; they cannot supply missing judgment, movement, or consequence. If a sentence becomes impressive only after formatting, rewrite the sentence.
- **Give big concepts an operating role**: ambitious concepts should identify their job in the passage. A broad concept should verify, coordinate, evaluate, route, explain, improve, or constrain something. If the role is unclear, the concept is decorative.
- **Let external-facing concepts emerge from motion**: high-level strategy, positioning, category, platform, system, or capability terms can appear in titles or conclusions, but the body should show the concrete loop or chain that earns them.
- **Do not let tables drive the prose**: tables are useful for comparison, sequence, or inspection, but table headers should not become awkward final-copy categories. If the table language sounds unnatural, rewrite the section from the scene and keep the table as a compact aid.
- **Check conceptual hierarchy before polishing**: source material, task forms, system capabilities, and future direction should not sit at the same level. When hierarchy is unclear, return to `intake-and-shape.md` before polishing.
- **Avoid exhibit-label evidence prose**: `X 说明 Y`, `X 表明 Y`, `X 意味着 Y`, and `X 证明 Y` often sound like annotations beside evidence. Prefer sentences where the fact enters an action, result, or consequence.
- **Stop patching when the paragraph is structurally wrong**: if a paragraph contains abstraction, field-listing, tool-name dumping, and oral connectors at the same time, rewrite from the scene instead of editing words locally.

## Style Repair

For weak prose, repair in this order:

1. Name the concrete situation.
2. Name the actor, object, record, or system involved.
3. Show the action, decision, state change, or consequence.
4. Only then keep the report's concept or term if it still earns its place.

When a sentence reads like a list, ask whether the items form a sequence, comparison, choice, hierarchy, or causal chain. If not, compress the list or replace it with the movement it was trying to imply.

When a sentence relies on a broad concept, ask what the concept does in this passage. If the answer is not visible in nearby material, replace the concept with the record, action, or consequence.
