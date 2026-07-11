---
name: reportage-writing
description: "Use when writing, rewriting, or cleaning up source-led report drafts; helps structure material-grounded prose and remove scaffolding, oral phrasing, translationese, and list-heavy writing."
---

# Reportage Writing

Reportage writing turns gathered material into a readable **scene**. The reader should feel the situation through records, people, objects, numbers, quotes, moments, and consequences. The writer's scaffolding stays invisible.

## Core Move

Do not start from the argument. Start from the material.

For each source, ask:

- What happened?
- Who or what was involved?
- Where is the trace?
- What changed after it happened?
- What concrete detail lets a reader believe it?

Then arrange those traces so the reader reaches the conclusion without being told how to think.

The material is not the protagonist. A record, number, screenshot, table, tool name, or quote belongs in the draft only when it makes an event, judgment, change, or consequence visible.

## Reference Loading

Use references as stage guides. Do not load every reference by default. Load the next reference only when the task reaches that stage or the user request directly calls for it.

- For a new report, major rewrite, or unclear structure, read `references/intake-and-shape.md` first.
- After the material and shape are clear, read `references/drafting.md` before drafting or revising body text.
- For Chinese prose, tone cleanup, style cleanup, oral phrasing, translationese, list-heavy prose, loose terminology, or exposed writing process, read `references/style.md`.
- Before final delivery, or when the user asks for a final pass, read `references/final-pass.md`.
- For small local edits, read only the reference that matches the requested operation.

Keep this skill domain-agnostic. Do not import domain-specific terminology, business structures, tool names, or project concepts unless they appear in the user's source material.

## Tool Discipline

Use tool calls to make the workflow visible when the tools are available and current system/developer instructions allow them.

- On stage start, completion, or transition, call `update_plan` with the active stage and status. Use these stage names: `intake/shape`, `drafting`, `style`, and `final-pass`.
- When user confirmation is needed, call `request_user_input` instead of asking only in prose. Use it for structure choices, reader or scope preferences, missing facts that change the narrative, and delivery-shape decisions.
- If a tool is unavailable or current system/developer instructions prohibit it, do not simulate the tool call. State the stage or question briefly in normal conversation and continue within the allowed interaction mode.
- Do not call tools merely to decorate progress. The call should reflect a real stage change, completion criterion, or decision that affects the report.

## Execution Order

1. Gather material and choose the report shape with `references/intake-and-shape.md`.
2. Draft through records, scene units, source slots, and concrete judgment with `references/drafting.md`.
3. Apply style diagnostics with `references/style.md` when the prose or user request calls for it.
4. Run the final scaffold and hook/payoff sweep with `references/final-pass.md` before delivery.

If the user asks only for one stage, stay in that stage and do not broaden the task unless the missing stage would make the result unreliable.
