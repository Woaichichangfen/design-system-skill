# Documentation Preparation and Delivery

Use this workflow only after QA reaches `QA_PASSED`, or after a documentation-only request receives a minimum QA preflight.

## Contents

- Preconditions
- Documentation proposal
- Coverage gate
- Metadata preparation
- Approval gate
- Approved mutations
- Documentation generation
- Validation and signoff

## Preconditions

Before proposing documentation:

- inspect the current component/set rather than relying on the first QA snapshot;
- confirm there is no Open Blocker;
- resolve questions that affect semantics, platform scope, or usage guidance;
- identify relevant real instances and composed examples;
- read `documentation-format.md` for layout and writing rules;
- tell the user roughly how many Figma calls documentation will use (usually 3-4) and batch the read, the approved write, and the validation screenshot accordingly.

Documentation work does not authorize structural repair. If a new component defect appears, return to the QA workflow and record it on the QA Board.

## Documentation proposal

Present one proposal in chat before writing to Figma. Include:

1. target documentation frame and whether it will be created or updated;
2. complete coverage map with the placement of every covered item;
3. resulting information architecture and the reason for every proposed omission;
4. exact property display-name rename mapping;
5. complete component-description draft;
6. any remaining accepted tradeoffs that the documentation should state.

Do not place omission reasons in the generated documentation. Explain them only in conversation. Do not generate empty sections or `N/A` rows.

## Coverage gate

Before proposing a documentation layout, evaluate every one of the 15 base Ready-to-Dev items and every complex-component supplement listed in `qa-checklist.md` Part 6. Separate content coverage from page structure. Record one decision and one placement for every item:

- `Covered`: place the necessary guidance in the page introduction, a dedicated section, a shared section, a table, an example, or a callout. `Covered` does not require a dedicated section.
- `Omit`: use only when the component genuinely has no applicable axis, content, platform difference, decision, or available source information. Explain the reason in chat; do not add `N/A` to Figma.

Use this proposal format:

| Checklist item | Coverage | Placement | Reason |
|---|---|---|---|
| Overview | Covered | Page introduction | Establishes purpose and boundary without a separate section |
| State | Covered | Configuration table | State is a component property axis and is explained with its live appearances |
| Type | Omit | — | Component has no independent Type axis |

One concise module may cover several checklist items when they share a decision model. Do not repeat the same rule merely to satisfy multiple checklist rows. Conversely, split a topic when one shared module would hide an important distinction or become hard to scan.

Use this adaptable baseline, not a fixed template:

1. page title and introduction: Overview;
2. Anatomy;
3. Usage: When to use and When not to use;
4. Configuration: applicable Type, Intent/Hierarchy, Size, State, Properties, Token Mapping, and Property Compatibility content;
5. Content & Responsive;
6. Behavior & Accessibility;
7. Do / Don't, placed last when it provides a meaningful visual summary.

Change, split, merge, or omit these presentation modules according to the component. Judge the result by whether it covers the applicable decisions comprehensively and helps a designer or developer select, configure, implement, and avoid misuse of the component. A fixed section count, visual compactness, exhaustive prose, or the checklist order alone is not a quality target.

Additional sections such as Placement or Examples may be added when they explain a component-specific decision not covered by the inventory. They do not replace the required coverage evaluation.

## Metadata preparation

### Property display names

Propose renames only when they improve clarity or align the component with the approved naming system.

- Use CamelCase with no spaces for multi-word property names: `HelpText`, `LeadingItem`, `PrimaryContrast`.
- Add an ASCII `?` only to boolean toggles: `HelpText?`, `LeadingItem?`, `Required?`.
- Do not add `?` to text, instance-swap, slot, or variant properties.
- Prefer semantic names over rendering commands: `Required?` rather than `Asterisk?`; `LeadingItem?` rather than `Show leading icon`.
- Preserve the intended meaning. A rename must not redefine behavior.
- Follow the display order: Type/Style, Intent, Hierarchy, Size, State, Direction/Alignment/Width, booleans, text, instance swaps, slots. Omit groups the component does not use.

Show every proposal as an exact mapping:

```text
Show leading icon -> LeadingItem?
help text -> HelpText
```

Do not propose adding, deleting, merging, or splitting properties in the documentation stage. Those are component changes owned by the designer and require a return to QA after completion.

### Component description

Draft the full description, not a fragment. Start with the use boundary, then describe only configuration that helps designers, developers, or AI select and apply the component.

Preferred pattern:

```text
Use [Component] when [specific product scenario and boundary]. [Variant] selects [options]. [State] represents [options]. [Boolean?] toggles [optional region]. [TextProperty] sets [copy]. [SwapProperty] swaps [instance or slot]. Avoid [important misuse].
```

Keep it concise enough to scan. Include actual property names and options, but do not invent behavior absent from the component.

## Approval gate

Wait for explicit designer approval of:

- every `Covered` or `Omit` decision, the placement map, and the resulting information architecture;
- every property rename mapping;
- the complete component description;
- the target frame or insertion location.

Treat edits in the designer's response as the new approved proposal. Ambiguous approval is not permission to mutate component metadata.

## Approved mutations

After approval, documentation-stage writes may:

- apply only the approved property display-name renames;
- apply only the approved component description;
- create or update the approved documentation frame and its contents.

They must not:

- add or delete component properties;
- change property types, options, preferred values, or defaults;
- change variant axes, combinations, or component structure;
- change tokens, variable bindings, Auto Layout, visual styling, or behavior;
- silently repair an issue discovered while documenting.

Before mutation, capture a compact snapshot of:

- property IDs/names, types, options, preferred values, and defaults;
- variant axes and combinations;
- representative instance overrides;
- existing component description.

After mutation, compare the snapshot. Confirm that only approved display names and the description changed. Verify property types, options, preferred values, defaults, variant combinations, and representative instance overrides are unchanged. If any unexpected change occurs, stop and report it; do not improvise a repair.

## Documentation generation

- Write all documentation in clear, plain English. Preserve exact Figma property, variant, layer, and token names verbatim.
- Explain decisions: when to choose a type, size, state, placement, or behavior, and what to avoid.
- Use live component instances for appearance comparisons.
- Clone real usage examples when available; preserve overrides and source dimensions.
- Keep live-instance structure read-only while composing documentation. Documentation may set existing text properties, instance-swap properties, booleans, and variant selections as reversible instance overrides; it must not edit the main component or restructure instance descendants.
- When documentation names concrete example copy, write that copy into the live instance's actual text properties or bound text layers. A caption that names an example while the instance still shows default copy does not pass.
- Do not use documentation-copy overlays, detached replicas, or unrelated text layers to impersonate component content. If a font or tool limitation blocks a real instance override, try an available compatible font override on the bound instance text layer and verify property readback. If a real instance still cannot be authored, stop and ask the designer to enable the font or provide an authored instance; do not fake the result.
- Use tables for comparisons, annotated specimens for meaningful anatomy, and Do/Don't cards for rules that benefit from visual contrast.
- Include an Appearance column whenever rendered differences affect selection.
- Let section count follow component complexity. Do not force documentation into a five-section skeleton or another predetermined count.
- Consolidate overlapping guidance and keep copy concise, but do not remove a decision, boundary, example, or implementation detail needed to use the component correctly.
- Reuse identical guidance across multiple rows when the same rule genuinely applies. Do not invent distinctions or vary wording merely to make each row look unique; prioritize semantic accuracy and useful differences.
- Place Do/Don't last when included so it summarizes the most important correct and incorrect uses after the underlying rules have been explained.
- Keep related components out of the documented component's main examples; use a related-pattern note when needed.
- Re-read the current component after approved metadata changes so documentation uses the final names and description.

Follow the layout patterns, fallback defaults, and screenshot-level checks in `documentation-format.md`. Generate the whole approved page in as few `use_figma` calls as possible, then validate it with one screenshot of the documentation frame.

## Validation and signoff

Validate before asking for final signoff:

### Metadata integrity

- Approved property names and description match the proposal exactly.
- Property types, options, preferred values, defaults, variant combinations, and instance overrides remain unchanged.
- No token, variable binding, Auto Layout, component structure, or visual behavior changed.

### Content integrity

- Overview, page/frame name, and section copy name the correct component.
- No stale copy remains from a reference component.
- All guidance is in English, and every decision-bearing table cell and guideline caption states a concrete decision rather than a generic adjective.
- Sections are meaningful and contain no empty or `N/A` placeholders.
- Every applicable checklist item maps to visible content, and shared placements cover each mapped item without redundant prose.
- A reader can identify when to use the component, how to configure it, how it behaves, and what to avoid without reconstructing the answer across repetitive text.
- Tables contain decision guidance and concrete examples rather than inventory-only prose.
- Repeated guidance across table rows is acceptable when the same decision rule applies; verify that shared wording is accurate for every affected row rather than forcing artificial differences.
- Named example values are present in the live instance's actual properties or bound text layers, not only in captions.

### Visual and structural integrity

- Documentation uses Auto Layout and the approved structure, in the file's own visual system when it has one.
- Text has visible height; rows are content-driven; examples are not clipped or stretched.
- Live instances preserve their source dimensions and overrides.
- Property readback and screenshots confirm the intended example copy is rendered by the live instance; no overlay, detached replica, or unrelated text layer supplies that copy.
- Do/Don't examples demonstrate different behaviors or contexts, not merely different colors or variants.
- A Don't example must visibly contain the incorrect behavior or context. A normal instance inside a warning-colored card with a negative caption does not pass.
- Keep each Do/Don't caption aligned with what the screenshot actually demonstrates; do not list additional failures that are not visible in the example.
- A screenshot of each changed documentation region shows no overlap, overflow, collapsed row, missing instance, or edge collision.

Report all created or modified Figma node IDs. Then enter `AWAITING_FINAL_SIGNOFF`. Mark the delivery complete only after the designer confirms the result.
