# Intake And Shape

Use this reference at the beginning of a new report, major rewrite, structure repair, or evidence-heavy revision. The goal is to prevent premature drafting and make the report shape follow the material.

## Table Of Contents

- [Stage Status](#stage-status)
- [Gather The Material](#gather-the-material)
- [Assess Confidence Before Asking](#assess-confidence-before-asking)
- [Choose The Shape](#choose-the-shape)
- [Confirm The Topology](#confirm-the-topology)
- [Extract Scene Units](#extract-scene-units)

## Stage Status

When `update_plan` is available and allowed, mark `intake/shape` as in progress when entering this stage. Mark it complete after the available material, intended reader, missing facts, report shape, and scene units are clear enough to draft.

When confirmation is needed, call `request_user_input` if it is available and allowed. Use it for questions that materially affect structure, reader, scope, positioning, missing facts, or delivery format. If it is unavailable or prohibited, ask the smallest possible plain-text question.

Do not ask questions that can be answered by reading the provided material.

## Gather The Material

Read the available source material before drafting: notes, documents, transcripts, logs, tables, photos, screenshots, datasets, examples, correspondence, meeting summaries, prior drafts, and reviewer feedback.

Completion criterion: you know the available material, the missing material, the intended reader, and the conclusion the draft should make credible.

## Assess Confidence Before Asking

Before asking the user, separate what is known, inferred, missing, and preference-dependent.

Ask only when:

- the missing fact changes the narrative structure;
- multiple plausible readings remain after reading the material;
- the decision is a preference or positioning choice;
- proceeding would force the writer to invent.

Do not ask when the answer can be found in the provided material.

Use `request_user_input` for these confirmations when the tool is available and allowed. Prefer concise options with a recommended default when the choice is a real tradeoff.

Completion criterion: every user question is tied to a concrete uncertainty that affects the draft.

## Choose The Shape

Pick the structure that fits the material, not a preset template. Before full drafting, propose the narrative shape when structure materially affects the result.

Common shapes:

- chronology: what happened over time;
- anatomy: what parts make up the situation;
- case chain: one or more representative cases;
- before/after: what changed and what stayed;
- dossier: a compact evidence packet around a claim;
- field note: what the material reveals from the ground.

Name:

- the intended reader path;
- the structure type;
- the sections;
- what each section lets the reader see;
- what is intentionally out of scope.

Completion criterion: the structure follows the strongest reader path through the material, and the user has accepted it or the task explicitly permits proceeding without confirmation.

## Confirm The Topology

For technical, strategic, operational, evaluative, or evidence-heavy drafts, confirm the conceptual topology before drafting:

- the top-level idea or claim;
- the lower-level tasks, evidence classes, or scene types;
- the current state shown by the material;
- the next extension or direction;
- the boundary with adjacent sections or documents;
- the forward hooks created by the opening and the later payoffs that need earlier setup.

Do not polish a paragraph when the hierarchy is wrong. If source material, task forms, capabilities, and future direction sit at the same level, repair the topology first.

## Extract Scene Units

Turn source material into small scene units. A scene unit is any concrete situation the reader can inspect.

Each scene unit should have:

- a subject: person, group, system, place, object, event, or institution;
- a trace: record, quote, number, image, file, artifact, timestamp, or observed detail;
- a movement: decision, change, conflict, result, failure, handoff, or consequence;
- a reason to appear: what it helps the reader understand.

Completion criterion: every major claim is backed by at least one scene unit or clearly marked source gap.
