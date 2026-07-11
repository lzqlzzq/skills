# Final Pass

Use this reference before delivery, when the user asks for a final pass, or when the draft may still expose the writer's planning notes. The goal is to remove scaffolding and verify that the report's setup, payoff, evidence, and conclusion hold together.

## Table Of Contents

- [Stage Status](#stage-status)
- [Remove The Writer](#remove-the-writer)
- [Run The Hook/Payoff Sweep](#run-the-hookpayoff-sweep)
- [Run The Chekhov Gun Sweep](#run-the-chekhov-gun-sweep)
- [Output Checks](#output-checks)

## Stage Status

When `update_plan` is available and allowed, mark `final-pass` as in progress before delivery review. Mark it complete after the remove-writer pass, hook/payoff sweep, Chekhov gun sweep, and output checks are done.

If the final pass exposes missing material, unresolved structure, or weak drafting, return to the relevant earlier stage and update the plan accordingly.

## Remove The Writer

Delete or rewrite language that exposes the drafting process:

- section self-descriptions;
- claims about what the text is about to prove;
- vague promises of future material;
- broad explanatory paragraphs that repeat the same claim;
- abstract labels that could be replaced by a concrete record or scene;
- writer-side explanations of document boundaries;
- material self-description such as `this material shows`, `this attachment demonstrates`, `the fact retained here is`, or `for this document, the key is`;
- generic slots like `add screenshot`, `add data`, or `add case`.

Also remove style residue:

- oral phrases that sound like spoken discussion rather than a written report;
- translationese connectors and vague references where the subject can be named;
- exhibit-label evidence prose, such as `这说明`, `这表明`, `这意味着`, `该材料证明`, or `由此可见`, unless the passage deliberately needs a formal analytical conclusion;
- question strings, action strings, or capability strings that behave like disguised lists;
- slogan-like contrast sentences that can be replaced by one direct claim;
- long item strings used in place of a clear relationship or sequence;
- abstract terms that have no nearby record, example, number, or consequence.

When a boundary matters, rewrite it as a factual relationship between objects, records, or adjacent materials instead of explaining what the draft does or does not cover.

Completion criterion: a reader can move through the text without seeing the writer's planning notes.

## Run The Hook/Payoff Sweep

Audit narrative hooks in both directions:

- Early terms, examples, numbers, metaphors, or claims create reader expectations. Later text should answer them.
- Later conclusions, terms, or capabilities should have visible earlier setup.
- If a setup will not pay off, remove or demote it.
- If a payoff appears without setup, add the setup or remove the payoff.

## Run The Chekhov Gun Sweep

Scan headings, diagrams, tables, bold text, backticked terms, named tools, metrics, metaphors, and one-off English terms.

Anything introduced as important should either:

- change a later decision;
- support a later claim;
- return as part of the conclusion;
- stay clearly local to one passage.

If it does not do one of those jobs, demote it to ordinary prose, remove the styling, replace it with reader-facing language, or delete it.

## Output Checks

A polished report draft is ready when:

- the opening gives the reader a concrete situation, not a thesis cloud;
- every section contains material, not only explanation;
- tables and diagrams clarify actual relations;
- missing items are marked as precise source slots;
- no generic placeholder remains;
- the text contains no material self-description, document self-description, reader-guiding judgment, or writer-side boundary explanation;
- adjacent-material relationships are written as factual relationships, not writing assignments;
- no domain-specific structure is imposed unless the source material demands it;
- no oral phrasing, translationese connector, empty term, or slogan carries a claim that should be carried by material;
- no paragraph consists only of explanation when a record, scene, source slot, or concrete example is needed;
- no long list of examples substitutes for sequence, comparison, causality, or judgment;
- the conclusion feels earned by the arranged material;
- a reader can understand the passage without knowing internal field names, table schemas, or tool names;
- bullet lists express sequence, state change, decisions, or consequences rather than disguised inventories;
- tables and bullets do not drive the narrative by themselves; prose still carries the situation, action, judgment, and consequence;
- conceptual hierarchy is stable: source material, task forms, capabilities, and future direction are not mixed at the same level;
- narrative hooks work both ways: early setups are paid off later, and later conclusions have earlier setup;
- Chekhov gun sweep passes: every styled term, named tool, metric, metaphor, and diagram either fires later, stays clearly local, or has been demoted or removed;
- one-off English terms do not create false master concepts; if they are only local evidence labels, they are unstyled or replaced with reader-facing language;
- current progress and future direction are connected when both are needed, instead of appearing as unrelated inventory and roadmap blocks;
- technical terms are carried by scenes and records, not used as substitutes for explanation;
- broad concepts have visible roles in the passage: what they verify, coordinate, decide, route, evaluate, or improve;
- Markdown formatting is sparse and helps scanning without replacing the prose;
- no question string, action string, or capability string substitutes for sequence, causality, judgment, or consequence;
- no polished sentence feels impressive while failing to advance the narrative.
