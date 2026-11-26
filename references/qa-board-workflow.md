# QA Board Workflow

Record QA findings on an on-canvas QA Board instead of native Figma Annotations. The board is built from ordinary frames and text, so it works on every Figma plan, including the free Starter plan, and every viewer of the file can see it.

## Contents

- Authorization boundary
- Workflow states
- Finding severity and category
- QA Board layout
- Card format
- Pins
- Designer handoff
- Placement and upsert rules
- First review
- Recheck
- Documentation gate
- Markdown fallback
- Reference scripts

## Authorization boundary

A request to QA a Figma component authorizes only:

- read-only inspection of relevant Figma nodes and context;
- creating one QA Board per component on the component's page, in empty canvas space;
- adding, updating, and moving QA cards between the board's columns;
- adding, updating, and removing numbered QA pins;
- removing an individual card and its pin only after either the designer moves it to `Resolved` and recheck confirms that exact finding passes, or the designer moves it to `Ignorable`, acceptance restrictions pass, and the decision is recorded in chat;
- removing the QA Board once it has no cards left;
- reporting findings and questions in chat.

It does not authorize moving, resizing, reparenting, or repairing any existing node; changing variants, component properties, tokens, variable bindings, styles, Auto Layout, component descriptions, or internal layers; or touching product examples, screens, live instances, documentation, and contextual UI. Do not repair a finding during QA. The designer owns component changes.

Only touch nodes this workflow created: the QA Board (named `QA Board · <component name>`), its cards, and pins named `QA Pin · QA-###`. Leave every other node, comment, and any native Annotation untouched.

## Workflow states

Use this state sequence:

```text
SCOPE_CONFIRMED
  -> QA_INSPECTING
  -> QA_BOARD_WRITTEN
  -> AWAITING_HUMAN_CHANGES
  -> QA_RECHECKING
       -> QA_BOARD_WRITTEN       when findings remain or new findings appear
       -> QA_PASSED              when no blocking open findings remain
  -> DOC_PLAN_PROPOSED
  -> DOC_PREPARING
  -> DOC_GENERATING
  -> DOC_VALIDATING
  -> AWAITING_FINAL_SIGNOFF
  -> DELIVERED
```

If the first review has no findings, create no board and move directly from `QA_INSPECTING` to `QA_PASSED`.

Supported entry modes:

- `deliver`: run the complete QA, human-fix, recheck, and documentation workflow.
- `QA only`: stop after findings or `QA_PASSED`.
- `recheck`: read the existing QA Board and review the designer's changes.
- `generate docs`: run at least a QA preflight before proposing documentation.
- `update docs`: inspect the current component and documentation, then use the same metadata approval and validation gates.

## Finding severity and category

Use one severity:

- `Blocker`: clear veto or release-stopping defect; documentation cannot proceed.
- `Major`: significant scenario, behavior, accessibility, structure, or maintenance defect. The designer may explicitly accept the tradeoff.
- `Minor`: localized quality issue that does not prevent documentation.
- `Question`: intended behavior or context must be clarified before judgment.
- `Metadata`: naming, ordering, description, or documentation-preparation issue that must not be changed during QA.

Use one category, written on the card:

- `Development`: structure, variants, property model, tokens, API, maintainability.
- `Interaction`: states, behavior, feedback, responsive interaction, hit behavior.
- `Accessibility`: accessible name, contrast, target size, nonvisual meaning, assistive behavior.
- `Content`: semantics, naming, text behavior, usage boundaries, localization.

A `Metadata` severity still uses the most relevant category, usually Development or Content.

## QA Board layout

One board per component or component set, named exactly `QA Board · <component name>`. It is a top-level frame on the same page as the component, with vertical Auto Layout:

1. Header: title `QA Board · <component name>`; a line with scope, platform, review round, and date; and a one-line instruction: `Fix the component, then drag a card to Resolved. Drag it to Ignorable to accept it as-is. Ask Claude to recheck when done.`
2. A horizontal row of three columns, each a vertical Auto Layout frame named exactly `Open`, `Resolved`, and `Ignorable`, with a column title text at the top.

Use Inter (Regular and Semi Bold) for all board text, because every Figma file can load it. Use a white board with a light gray border so it reads as a note, not as product UI.

Place the board in empty canvas space to the right of the component. If that area overlaps other content, place it to the right of everything on the page. Never move existing nodes to make room.

## Card format

Assign stable IDs in review order: `QA-001`, `QA-002`, and so on. Never reuse an ID for a different issue. The card frame's layer name is exactly the QA ID.

Each card is a fixed-width (about 360 px) vertical Auto Layout frame containing:

```text
[Major]                                   <- colored severity badge
QA-003 · Loading changes the button width <- title
Problem: Loading causes layout movement.
Observed: The Loading variant is 16 px narrower than Default.
Expected: Preserve the rendered size while replacing the content with a loading indicator.
Target: Button / State=Loading (12:345)
Category: Development
Round: 1 · 2026-07-16
```

Severity badge colors: Blocker `#D92D20`, Major `#F79009`, Minor `#2E90FA`, Question `#7A5AF8`, Metadata `#667085`.

The `Target` line records the affected node's name and ID so recheck can find it again. Keep the title concrete and short. Put one issue on one card. Do not combine unrelated findings to reduce count.

Allowed lifecycle outcomes:

- `Open`: still reproducible or awaiting action or answer. The card sits in the `Open` column.
- `Resolved`: the designer's signal that the component changed. After recheck confirms the finding no longer reproduces, remove the card and its pin instead of keeping a record.
- `Accepted`: the designer explicitly accepted a Major, Minor, or contextual tradeoff by moving the card to `Ignorable`. Record the decision in chat, then remove the card and its pin.
- `Superseded`: replaced by another QA ID because the scope or diagnosis materially changed. Remove the old card and pin and say so in chat.

## Pins

For every card, place one small numbered pin so the designer can see which part of the component the finding is about:

- a 24 x 24 circle frame filled with the severity color, containing the QA number in white Inter Semi Bold (`3` for `QA-003`);
- named exactly `QA Pin · QA-003`;
- a top-level child of the page, never inside the component, variant, or instance;
- positioned at the top-left corner of the affected node's absolute bounds, offset by -12 px on both axes. When several findings target the same node, line their pins up side by side, 28 px apart;
- locked, so it is not dragged by accident.

If the component later moves, pins do not follow. Recheck repositions the pins of remaining cards.

## Designer handoff

The column a card sits in is the designer's action signal:

- Dragging a card to `Resolved` means "I changed the component; please recheck this QA ID." It does not mean QA has passed.
- Dragging a card to `Ignorable` means explicit acceptance. On the next review, confirm that acceptance is allowed, record the QA ID, accepted tradeoff, and documentation impact in chat, then remove the card and its pin.
- Do not require the designer to edit card text.
- A Blocker cannot be accepted through `Ignorable` alone. Ask in chat whether to fix it, reclassify it with evidence, or change the delivery scope.
- A Question that affects documentation meaning cannot be ignored without an answer. A nonblocking contextual Question may be accepted after confirming it does not change the documented contract.
- Accepted tradeoffs that affect usage guidance must be surfaced in the documentation proposal.

Answer Questions in the conversation by stable QA ID, for example `QA-006: Pressed feedback is supplied by the parent layer.` Add a `Designer answer:` line to the same card and reassess it:

- if the answer removes the ambiguity and confirms no defect, remove the card and pin;
- if the answer confirms a defect, keep the same QA ID and change the card to the appropriate severity and category;
- if the answer explicitly accepts an intentional behavior and it is eligible for acceptance, record it in chat, then remove the card and pin;
- if the answer is insufficient, keep the Question and ask the smallest necessary follow-up.

A designer may instead type the answer into the card and move it to `Resolved`; read the answer before judging.

## Placement and upsert rules

- Point a component-set-wide problem's pin at the component set.
- Point a variant-specific problem's pin at that variant.
- Point an internal problem's pin at the smallest stable node that demonstrates it.
- Point a contextual behavior problem's pin at the affected component or instance, not at an arbitrary documentation frame.
- Prefer nodes likely to survive the designer's fix. If the exact faulty layer may be replaced, target its stable parent and name the child in `Observed`.
- Before adding a card, search the board for its QA ID. If it exists, replace it in place, keeping its column unless the outcome moves it. Otherwise append it to `Open`.
- Never duplicate an open finding merely because the review round changed.
- Do not keep `Ignorable` or accepted findings on the canvas as decision history. Keep decisions in the task summary and, when relevant, the documentation proposal.

## First review

1. Confirm the Figma file, page, target component/set, requested mode, and platform scope. Tell the user the expected number of Figma calls (usually 2-3).
2. Read `qa-checklist.md`. In one batched read, collect the target, related variants, nested components, property definitions, variable/style bindings, sizes, text content, nearby examples, representative instances, and whether a QA Board already exists.
3. Keep a review ledger of checklist IDs and outcomes in the working context. Do not write pass records to Figma.
4. In one write call, create or update the QA Board and pins for findings only.
5. Report in chat:
   - reviewed scope and the QA Board node ID;
   - counts by severity;
   - Blockers and questions first;
   - whether documentation is blocked;
   - how to hand back (drag to `Resolved` or `Ignorable`, then ask for a recheck);
   - any finding whose target node could not be found, so it has no pin;
   - that component repair remains with the designer.
6. Stop in `AWAITING_HUMAN_CHANGES` unless no blocking open finding exists and the user explicitly wants to continue.

## Recheck

Start recheck after the designer says the component was modified, asks for another review, or has moved cards on the board. Use about 2 Figma calls: one batched read of the board plus every target node, and one write.

1. Read every card on the QA Board: its QA ID, current column, severity, category, `Target` node ID, and any `Designer answer`.
2. Process `Ignorable` cards as explicit acceptance, subject to the Blocker and Question restrictions above. Record each QA ID, accepted tradeoff, and documentation impact in chat, then remove the card and its pin.
3. Reinspect each `Resolved` card's target node, parent component/set, and relevant live instances.
4. Complete one outcome per QA ID:
   - if the finding no longer reproduces, remove the card and its pin;
   - if it remains, move the card back to `Open`, update `Observed` and `Round`, and reposition its pin;
   - use `Superseded` only when a new QA ID more accurately represents a materially different issue.
5. Leave `Open` cards in place, but reposition their pins if the target moved.
6. Assign a new ID to a genuinely new issue.
7. Do not recreate a previously accepted finding unless a regression or changed scope is observed; within the same delivery task, reuse the recorded QA ID and state why.
8. If the board has no cards left, remove the board.
9. Summarize passed-and-removed, accepted-and-removed, remaining, blocked-from-acceptance, and new counts in chat.

Gating rules:

- Any `Open` Blocker prevents documentation generation.
- An `Open` Major normally returns to human changes; moving it to `Ignorable` is explicit designer acceptance.
- An `Open` Minor does not block documentation.
- A Question is removed after the answer removes the ambiguity and QA confirms no defect, or becomes a severity-backed finding if the answer confirms a problem.
- Metadata findings move to documentation preparation and still require approval before mutation.

## Documentation gate

Enter `QA_PASSED` only when:

- no Open Blocker remains;
- no Major remains unless it is explicitly accepted by the designer;
- questions that affect documentation meaning are answered;
- the recheck scope and outcome have been reported in chat.

Then propose the documentation outline, omissions, property rename mapping, and component-description draft. Do not apply any metadata change until the designer explicitly approves that proposal.

## Markdown fallback

When Figma writes are unavailable, the user lacks edit access, or the plan's tool-call limit is reached, report the findings in chat as a Markdown checklist using the same card fields:

```markdown
- [ ] **QA-003 · Loading changes the button width** — Major · Development
  - Problem: Loading causes layout movement.
  - Observed: The Loading variant is 16 px narrower than Default.
  - Expected: Preserve the rendered size while replacing the content with a loading indicator.
  - Target: Button / State=Loading (12:345)
```

State clearly that nothing was written to the Figma file. The designer can reply with QA IDs they fixed or accept, and recheck proceeds from that reply.

## Reference scripts

Adapt these Plugin API scripts to the execution rules from `figma-use`. Each is designed to run as a single `use_figma` call. Fill in the inputs at the top and do not split them into per-node calls.

### Create or update the board and pins

```js
// ---- Inputs ----
const COMPONENT_ID = "12:300";          // target component or component set
const SCOPE = "Mobile · Button component set";
const ROUND = 1;
const DATE = "2026-07-16";
const findings = [
  // column is optional: "Open" (default), "Resolved", or "Ignorable"
  { id: "QA-003", severity: "Major", category: "Development",
    title: "Loading changes the button width",
    problem: "Loading causes layout movement.",
    observed: "The Loading variant is 16 px narrower than Default.",
    expected: "Preserve the rendered size while replacing the content with a loading indicator.",
    targetId: "12:345" },
];
const REMOVE_IDS = [];                  // QA IDs to remove (passed, accepted, or superseded)

// ---- Helpers ----
const COLORS = { Blocker: "#D92D20", Major: "#F79009", Minor: "#2E90FA", Question: "#7A5AF8", Metadata: "#667085" };
const rgb = (h) => ({ r: parseInt(h.slice(1, 3), 16) / 255, g: parseInt(h.slice(3, 5), 16) / 255, b: parseInt(h.slice(5, 7), 16) / 255 });
const solid = (h) => [{ type: "SOLID", color: rgb(h) }];
await figma.loadFontAsync({ family: "Inter", style: "Regular" });
await figma.loadFontAsync({ family: "Inter", style: "Semi Bold" });

function text(chars, size, bold, color) {
  const t = figma.createText();
  t.fontName = { family: "Inter", style: bold ? "Semi Bold" : "Regular" };
  t.fontSize = size;
  t.characters = chars;
  t.fills = solid(color || "#101828");
  return t;
}
function stack(name, direction, gap, pad) {
  const f = figma.createFrame();
  f.name = name;
  f.layoutMode = direction;
  f.itemSpacing = gap;
  f.paddingTop = f.paddingBottom = f.paddingLeft = f.paddingRight = pad;
  f.primaryAxisSizingMode = "AUTO";
  f.counterAxisSizingMode = "AUTO";
  f.fills = [];
  return f;
}
function addFill(parent, node) {          // full-width wrapping text inside a fixed-width card
  parent.appendChild(node);
  node.layoutSizingHorizontal = "FILL";
  node.textAutoResize = "HEIGHT";
}

const component = await figma.getNodeByIdAsync(COMPONENT_ID);
if (!component) throw new Error("Component not found: " + COMPONENT_ID);
let page = component;
while (page.type !== "PAGE") page = page.parent;
await figma.setCurrentPageAsync(page);   // new nodes are created on the component's page
const boardName = "QA Board · " + component.name;

// ---- Board ----
let board = page.findChild((n) => n.name === boardName);
let created = false;
if (!board) {
  created = true;
  board = stack(boardName, "VERTICAL", 24, 32);
  board.fills = solid("#FFFFFF");
  board.strokes = solid("#D0D5DD");
  board.cornerRadius = 16;
  page.appendChild(board);
  const header = stack("Header", "VERTICAL", 8, 0);
  header.appendChild(text(boardName, 28, true));
  header.appendChild(text("Meta", 14, false, "#475467"));
  header.appendChild(text("Fix the component, then drag a card to Resolved. Drag it to Ignorable to accept it as-is. Ask Claude to recheck when done.", 14, false, "#475467"));
  board.appendChild(header);
  const row = stack("Columns", "HORIZONTAL", 24, 0);
  board.appendChild(row);
  for (const name of ["Open", "Resolved", "Ignorable"]) {
    const col = stack(name, "VERTICAL", 12, 16);
    col.fills = solid("#F2F4F7");
    col.cornerRadius = 12;
    col.counterAxisSizingMode = "FIXED";
    col.resize(392, 100);
    col.primaryAxisSizingMode = "AUTO";
    col.appendChild(text(name, 16, true));
    row.appendChild(col);
  }
}
const meta = board.findOne((n) => n.type === "TEXT" && n.parent.name === "Header" && n.parent.children.indexOf(n) === 1);
if (meta) meta.characters = SCOPE + " · Round " + ROUND + " · " + DATE;
const column = (name) => board.findOne((n) => n.type === "FRAME" && n.name === name && n.parent.name === "Columns");

// ---- Remove ----
for (const id of REMOVE_IDS) {
  const card = board.findOne((n) => n.type === "FRAME" && n.name === id);
  if (card) card.remove();
  const pin = page.findChild((n) => n.name === "QA Pin · " + id);
  if (pin) pin.remove();
}

// ---- Upsert cards and pins ----
const result = { cards: [], pins: [], missingTargets: [] };
for (const f of findings) {
  const old = board.findOne((n) => n.type === "FRAME" && n.name === f.id);
  const colName = f.column || (old ? old.parent.name : "Open");
  const col = column(colName);
  let index = col.children.length;
  if (old && old.parent === col) index = col.children.indexOf(old);
  if (old) old.remove();

  const target = await figma.getNodeByIdAsync(f.targetId);
  if (!target) result.missingTargets.push(f.id);

  const card = stack(f.id, "VERTICAL", 6, 16);
  card.fills = solid("#FFFFFF");
  card.strokes = solid("#EAECF0");
  card.cornerRadius = 10;
  card.counterAxisSizingMode = "FIXED";
  card.resize(360, 100);
  card.primaryAxisSizingMode = "AUTO";

  const badge = stack("Severity", "HORIZONTAL", 0, 4);
  badge.paddingLeft = badge.paddingRight = 8;
  badge.cornerRadius = 6;
  badge.fills = solid(COLORS[f.severity] || "#667085");
  badge.appendChild(text(f.severity, 12, true, "#FFFFFF"));
  card.appendChild(badge);

  addFill(card, text(f.id + " · " + f.title, 16, true));
  const lines = [
    "Problem: " + f.problem,
    "Observed: " + f.observed,
    "Expected: " + f.expected,
    "Target: " + (target ? target.name : "(not found)") + " (" + f.targetId + ")",
    "Category: " + f.category,
    "Round: " + ROUND + " · " + DATE,
  ];
  if (f.answer) lines.push("Designer answer: " + f.answer);
  for (const line of lines) addFill(card, text(line, 13, false, "#344054"));
  col.insertChild(index, card);
  result.cards.push({ id: f.id, nodeId: card.id, column: colName });

  const oldPin = page.findChild((n) => n.name === "QA Pin · " + f.id);
  if (oldPin) oldPin.remove();
  if (target && target.absoluteBoundingBox) {
    const pin = stack("QA Pin · " + f.id, "HORIZONTAL", 0, 0);
    pin.primaryAxisSizingMode = pin.counterAxisSizingMode = "FIXED";
    pin.resize(24, 24);
    pin.primaryAxisAlignItems = pin.counterAxisAlignItems = "CENTER";
    pin.cornerRadius = 12;
    pin.fills = solid(COLORS[f.severity] || "#667085");
    pin.appendChild(text(String(parseInt(f.id.replace(/\D/g, ""), 10)), 11, true, "#FFFFFF"));
    page.appendChild(pin);
    // Several findings on one layer: line their pins up side by side instead of stacking them
    const px = target.absoluteBoundingBox.x - 12, py = target.absoluteBoundingBox.y - 12;
    const taken = (x) => page.children.some((n) => n !== pin && n.name.startsWith("QA Pin · ") && n.x === x && n.y === py);
    let x = px;
    while (taken(x)) x += 28;
    pin.x = x;
    pin.y = py;
    pin.locked = true;
    result.pins.push({ id: f.id, nodeId: pin.id });
  }
}

// ---- Place a new board in empty space; never move existing nodes ----
if (created) {
  const box = component.absoluteBoundingBox;
  const others = page.children.filter((n) => n !== board && !n.name.startsWith("QA Pin · ") && n.absoluteBoundingBox);
  const hits = (x, y) => others.some((n) => {
    const b = n.absoluteBoundingBox;
    return x < b.x + b.width && x + board.width > b.x && y < b.y + b.height && y + board.height > b.y;
  });
  let x = box.x + box.width + 200;
  let y = box.y;
  if (hits(x, y)) x = Math.max(...others.map((n) => n.absoluteBoundingBox.x + n.absoluteBoundingBox.width)) + 400;
  board.x = x;
  board.y = y;
}

const cardsLeft = board.findAll((n) => n.type === "FRAME" && /^QA-\d+$/.test(n.name)).length;
if (cardsLeft === 0) { board.remove(); result.boardRemoved = true; } else { result.boardId = board.id; }
return result;
```

To recheck, call the same script with `findings` holding only the cards that changed (for example a failed `Resolved` card with `column: "Open"`, new `observed` text, and the next `ROUND`) and `REMOVE_IDS` holding the passed and accepted QA IDs. Pins of untouched `Open` cards keep their position. Include those cards in `findings` unchanged if their target moved, so their pins are repositioned.

### Read the board

```js
const BOARD_PAGE_NODE_ID = "12:300";   // any node on the board's page, usually the component
const COMPONENT_NAME = "Button";
let page = await figma.getNodeByIdAsync(BOARD_PAGE_NODE_ID);
while (page.type !== "PAGE") page = page.parent;
const board = page.findChild((n) => n.name === "QA Board · " + COMPONENT_NAME);
if (!board) return { board: null };
const cards = board.findAll((n) => n.type === "FRAME" && /^QA-\d+$/.test(n.name)).map((card) => ({
  id: card.name,
  column: card.parent.name,
  severity: card.findOne((n) => n.type === "TEXT" && n.parent.name === "Severity")?.characters,
  lines: card.findAll((n) => n.type === "TEXT" && n.parent === card).map((t) => t.characters),
}));
return { boardId: board.id, cards };
```

Combine the board read with the target-node inspection in the same call during recheck.
