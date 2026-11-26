---
name: figma-component-delivery
description: Review and deliver existing Figma design-system components through a human-gated workflow that works on any Figma plan, including the free Starter plan. Audit components against the bundled QA checklist, record findings on an on-canvas QA Board with numbered pins, recheck after designer changes, prepare approved component descriptions and property renames, and generate or update English component documentation. Use when the user asks to QA, recheck, document, ready-to-dev, or deliver a Figma component or component set. Do not use to build components from scratch or autonomously repair component structure.
---

# Figma Component Delivery

Deliver existing components through QA, designer-controlled repair, recheck, approved metadata preparation, and documentation. Keep component repair under human control.

This skill does not use Figma's native Annotations (a paid-plan feature). Findings are written as ordinary frames and text on a QA Board beside the component, so the workflow works on every Figma plan.

## Select the entry mode

Determine the mode from the request:

- `deliver`: run the complete workflow.
- `QA only`: inspect and record findings on the QA Board, then stop after reporting the result.
- `recheck`: revisit the QA Board after designer changes.
- `generate docs`: run a minimum QA preflight, propose metadata and sections, then generate documentation after approval.
- `update docs`: compare the current component with its documentation, run the same preflight and approval gates, then update the documentation.

Confirm the target file/page/node and platform scope from the Figma URL or context. Default to Mobile unless Web, Desktop, or cross-platform scope is explicitly stated. Ask only for information that cannot be discovered and would materially change the review.

Do not use this skill to build a component from zero. Do not silently turn a QA request into component repair.

## Load the references

Load detailed rules only when their stage begins:

- For QA, delivery, or recheck, read [qa-checklist.md](references/qa-checklist.md) and [qa-board-workflow.md](references/qa-board-workflow.md) completely before inspecting or writing to the QA Board.
- When QA passes and documentation is requested, read [documentation-workflow.md](references/documentation-workflow.md) and [documentation-format.md](references/documentation-format.md) completely before proposing or generating documentation.
- For documentation-only entry modes, read all four references because the QA preflight and metadata boundary still apply.

Treat the references as authoritative for detailed thresholds, exceptions, severity, lifecycle, layout measurements, and validation checks. Do not invent stricter evidence requirements.

## Write in English

Write every QA Board card, chat summary, component description, and documentation page in English. Preserve exact Figma Property, Variant, Layer, Component, Token, and variable names verbatim, even when they are in another language.

## Use Figma safely and sparingly

Free Starter plans and View/Collab seats get only a small monthly allowance of Figma MCP tool calls (about 20 per month at the time of writing). Treat every Figma call as scarce:

- Load the `figma-use` skill once per session, before the first `use_figma` call, and follow its execution rules.
- Batch work. Prefer one read script that collects everything a stage needs and one write script that applies everything a stage produces. Never inspect node by node or variant by variant in separate calls.
- Target budgets: QA about 2-3 calls (read, write board, optional screenshot); recheck about 2 calls; documentation about 3-4 calls (preflight read, approved write, validation screenshot, one fix-up if needed).
- Before starting a stage, tell the user roughly how many Figma calls it will use.
- If a call fails with a tool-call-limit error, stop calling Figma. Return the findings or proposal as a Markdown report in chat using the card format from `qa-board-workflow.md`, and say that nothing further was written to the file.
- If Figma write tools are unavailable or the user lacks edit access, return the same Markdown report and do not claim that anything was written.

Boundaries that always apply:

- Write findings only as QA Board cards and pins as defined in `qa-board-workflow.md`. Never write findings inside a component, variant, instance, or documentation frame.
- Place the QA Board in empty canvas space. Never move, resize, or reparent existing nodes to make room.
- Create nothing for a passing check.
- Reuse an existing QA Board for the same component and update cards by stable QA ID.

## Run the workflow

### 1. Inspect without repairing

Inspect the target component/set, relevant variants, nested components, nearby examples, and representative live instances against `qa-checklist.md`, in one batched read where possible.

During QA, permitted writes are limited to creating and updating the QA Board and its pins. Do not resize, move, reparent, repair, or otherwise modify variants, properties, tokens, variable bindings, Auto Layout, styles, layers, component descriptions, examples, or product instances.

Judge observable problems. Pass process steps that cannot be inferred from the artifact when no explicit contradiction exists.

### 2. Record findings and hand back

Write one card per issue in the QA Board's `Open` column, with a numbered pin next to the smallest stable affected node. Follow the ID, title, body, category, severity, and lifecycle rules in `qa-board-workflow.md`.

Report the reviewed scope, counts by severity, open Blockers/questions, whether documentation is blocked, and the QA Board node ID. Tell the designer how to hand back: fix the component, then drag each card to `Resolved`, or drag it to `Ignorable` to accept it as-is. Then stop for designer review and changes. A QA request authorizes these QA Board writes; individual findings do not need separate confirmation.

If there are no findings, create no board and report `QA_PASSED`.

### 3. Recheck after human changes

Begin only when the designer says the component was changed or asks for recheck. Read the QA Board and treat each card's column as the designer's signal. Reinspect the affected node, parent set, and relevant instances by stable QA ID.

When a `Resolved` card passes, remove that card and its pin. When it fails, move the card back to `Open` and update its Observed text and review round. Treat a card the designer moved to `Ignorable` as explicit acceptance for Major, Minor, or Metadata findings. After confirming the item is eligible for acceptance, record the QA ID, accepted tradeoff, and documentation impact in chat, then remove that card and its pin. Never auto-accept a Blocker or a Question that affects documentation meaning. Remove the whole QA Board once it has no cards left.

Do not fix remaining findings. Return to the designer when an Open Blocker remains. Treat a Major as accepted only after explicit designer acceptance.

### 4. Propose documentation and metadata

After QA passes, present all of the following before any documentation-stage mutation:

- documentation target;
- a complete coverage map that marks every base and supplemental documentation item as `Covered` or `Omit` and names the proposed placement for every covered item;
- the resulting information architecture and the reason for every `Omit`, explained in chat only;
- exact property display-name rename mapping;
- complete component-description draft;
- accepted tradeoffs that should appear in guidance.

Wait for explicit approval of the coverage map, information architecture, and metadata proposal. Do not interpret general enthusiasm as approval of an unseen omission, placement, rename, or description.

### 5. Apply only approved metadata and generate docs

Capture the pre-change metadata snapshot required by `documentation-workflow.md`. Apply only approved property display-name renames and the approved component description.

Do not add/delete properties, change types/options/defaults/preferred values, restructure variants, or modify tokens, variable bindings, Auto Layout, visuals, or behavior. If the component needs any such change, return it to the designer and re-enter QA after their edit.

Generate or update the approved documentation using live instances and real examples, in the file's own visual system when it has one and the defaults in `documentation-format.md` when it does not. Populate named example copy through the live instance's actual text properties or bound text overrides. Never simulate component copy with an overlay, detached replica, or unrelated text layer. Include only meaningful sections. Follow `documentation-format.md` for structure and visual validation.

### 6. Validate and request final signoff

Verify that metadata changed exactly as approved and that property types, options, defaults, preferred values, variant combinations, and representative instance overrides are unchanged. Validate documentation content, layout, live-instance sizing, and screenshots as specified in the references.

Report created or modified Figma node IDs and the validation result. Stop in final-signoff state until the designer confirms delivery. Keep accepted tradeoffs in the task summary and approved documentation guidance when relevant, not on the canvas.

## Preserve the human gates

Never skip these gates:

1. QA findings -> designer reviews and changes the component.
2. Recheck passes -> designer approves the exact documentation and metadata proposal.
3. Documentation validates -> designer gives final signoff.

If a request begins later in the workflow, run the minimum preceding checks needed to preserve these gates.
