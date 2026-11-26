# Figma Component Delivery Skill

An AI agent skill that takes an existing Figma component from QA to ready-to-hand-off documentation. The agent inspects, records findings, rechecks, and writes documentation. The designer stays in control: they decide on and make every component fix.

It works on every Figma plan, including the free Starter plan. Findings are written as note cards on a **QA Board** next to your component rather than with Figma's paid-plan native Annotations.

## What it does

- Checks a component, its variants, properties, tokens, Auto Layout, content, responsive behavior, and accessibility against a bundled QA checklist.
- Writes each finding as a card on a QA Board beside the component, with a small numbered pin pointing at the affected layer.
- Lets you hand findings back by dragging cards to **Resolved** (I fixed it) or **Ignorable** (I accept it as-is), then rechecks by QA ID.
- After QA passes, proposes a documentation outline, property renames, and a component description for your approval.
- Generates English documentation in your file's own styles when it has them, with sensible defaults when it does not.
- Uses real component instances and real example copy, never overlays, detached copies, or fake components.

## Workflow

```text
Confirm scope
  → QA check
  → Write the QA Board
  → Designer fixes the component and drags cards to Resolved / Ignorable
  → Recheck by QA ID
  → Propose documentation coverage, outline, and metadata
  → Designer approves
  → Generate and validate documentation
  → Designer gives final signoff
```

Entry modes:

- `deliver`: the full workflow.
- `QA only`: check and record findings only.
- `recheck`: review the cards you moved on the QA Board.
- `generate docs`: run a quick QA preflight, then propose and generate documentation.
- `update docs`: compare the component with its existing documentation and update it.

## The QA Board

```text
QA Board · Button
┌────────────┬────────────┬────────────┐
│ Open       │ Resolved   │ Ignorable  │
│ [Major]    │            │            │
│ QA-001 ... │            │            │
│ [Minor]    │            │            │
│ QA-002 ... │            │            │
└────────────┴────────────┴────────────┘
```

- One card per issue, with a stable ID such as `QA-003`, a severity, the problem, what was observed, what is expected, and the affected layer.
- A numbered pin (for example ③) marks the affected layer on the canvas. Pins are locked so you don't move them by accident.
- To hand back: fix the component, drag the card to **Resolved**, then ask the agent to recheck. Drag a card to **Ignorable** to accept the tradeoff without changing anything.
- Passed and accepted cards are removed during recheck, together with their pins. When no cards remain, the board is removed too.
- Blockers can't be dismissed through Ignorable, and Questions that change the documentation need an answer first.

## What QA will never touch

QA only reads your file and writes the QA Board and pins. It never moves, resizes, or edits components, variants, properties, tokens, variable bindings, Auto Layout, descriptions, layers, styles, examples, or screens. The board is placed in empty canvas space, so nothing on your page is moved to make room.

## Requirements

- **An AI agent that supports skills and Figma's remote MCP server** with write-to-canvas (`use_figma`). Examples include Claude Code, Claude Desktop, Codex, and Cursor. Check Figma's current list of supported clients.
- **The Figma MCP server connected and the `figma-use` skill available.** The Figma MCP server provides it.
- **Edit access to the Figma file.** Without it, the skill returns findings as a Markdown checklist in chat instead of writing to the file.
- **Mind the free-plan call allowance.** Starter plans and View/Collab seats get a small monthly allowance of Figma MCP tool calls (about 20 per month at the time of writing). The skill batches its work to about 2-3 calls for QA, about 2 for a recheck, and about 3-4 for documentation, and tells you the estimate before each stage. If the allowance runs out, it switches to a Markdown report in chat.
- **Practice on a small component first,** such as a button or tag, in a copy of your file.

## Example prompts

```text
Use $figma-component-delivery to fully deliver this component:
https://www.figma.com/design/...?...node-id=...
```

```text
Use $figma-component-delivery to QA this component only and put the findings on a QA Board:
https://www.figma.com/design/...?...node-id=...
```

```text
I fixed QA-003 and QA-006 and moved them to Resolved, and moved QA-009 to Ignorable. Please recheck.
```

In Claude, you can also simply describe the task. The skill triggers on requests to QA, recheck, document, or deliver a Figma component.

## Repository structure

```text
.
├── SKILL.md
├── README.md
├── agents/
│   └── openai.yaml
└── references/
    ├── qa-board-workflow.md
    ├── documentation-format.md
    ├── documentation-workflow.md
    └── qa-checklist.md
```

- `SKILL.md`: entry modes, main workflow, Figma call budget, and the human approval gates.
- `references/qa-checklist.md`: the QA checklist and judgment boundaries.
- `references/qa-board-workflow.md`: QA Board layout, card format, pins, handoff, recheck, Markdown fallback, and reference scripts.
- `references/documentation-workflow.md`: documentation coverage, metadata approval, and generation steps.
- `references/documentation-format.md`: documentation layout, with "use the file's system first" rules and fallbacks.

## Install

- **Claude:** zip the folder and upload it as a custom skill in Claude's settings, or place the folder in `~/.claude/skills/` for Claude Code.
- **Codex:** install the folder as a Codex skill or place it in your personal skills directory.

The skill name is:

```text
figma-component-delivery
```
