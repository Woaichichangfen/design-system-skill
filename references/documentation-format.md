# Documentation Format

Use this reference to create component documentation. It describes a proven default layout. Whenever the file already has its own documentation pages, text styles, variables, or documentation components, follow the file's system first and use the values below only to fill gaps. Adapt content to the actual component; never preserve stale copy from a page used as a template.

## Contents

- Use the file's system first
- Frame structure
- Page and section notes
- Anatomy
- Comparison grids
- Real examples
- Guideline cards
- Writing and visual checklist

## Use the file's system first

Collect these in the documentation preflight read, in the same call as the component inspection:

- existing documentation frames for other components, to copy their structure and spacing;
- local and library text styles, color variables, and effect styles;
- a documentation note or heading component, if one exists. Look for component names containing words such as `note`, `doc`, `header`, `heading`, or `section title`;
- check and cross icons, if they exist. Look for icon components named with words such as `check`, `success`, `done`, `close`, `cross`, `x`, or `error`.

Use what exists. When something is missing, use the fallback in the relevant section below. Do not ask the designer to create missing documentation components; the fallbacks are complete.

## Frame structure

Use one tall component documentation frame:

- outer frame: width `2346`, vertical Auto Layout, padding `64`, item spacing `128`. Narrow it (for example to `1600`) when the component and its tables are small; keep the padding and spacing;
- inner section width: the outer width minus the padding (`2218` at the default width);
- section frame: vertical Auto Layout, item spacing `32`;
- section header: the file's documentation note component when one exists; otherwise a vertical Auto Layout frame named `Section note` containing a title text and a body text, item spacing `8`;
- section body: usually `Main frame`, `Collection`, `Grid`, or `Guideline cards`.

Use these typography roles. Map each role to the closest existing text style in the file. When the file has no suitable style, use Inter, which every Figma file can load (Semi Bold for titles, Regular for body):

- page title: Semi Bold, `64`, auto line height;
- page supporting text: Regular, `18`, line height `26`, tertiary content color;
- section title: Semi Bold, `20`, line height `28`, primary content color;
- section body and table body: Regular, `18`, line height `26`;
- secondary bullets: Regular, `16`, line height `24`, tertiary content color;
- card caption: Regular, `14`, line height `20`, tertiary content color.

Load every font before writing text. If a font from the file's style cannot be loaded, fall back to Inter for that role instead of stopping.

Use the file's color variables for primary, tertiary, surface, and border colors when they exist. Otherwise use: primary text `#101828`, tertiary text `#667085`, neutral surface `#fbfbfb`, border `#EAECF0`. Do not silently substitute a different visual system when the file already provides one.

## Page and section notes

Start with a large page note (the file's documentation note component, or a `Section note` frame with page-title and supporting-text roles):

- title: the component name;
- supporting text: about two concise sentences;
- purpose: state what the component helps users do and its highest-level selection boundary.

Start every section with a compact section note:

- use a short noun phrase such as `Anatomy`, `State`, `Size`, or `Content rules & accessibility`;
- write one or two short guidance paragraphs;
- explain how to decide, not merely what variants exist.

Useful formulas:

```text
Use [topic] to identify...
Choose [variant] by [decision criterion].
Use [default] by default. Use [special case] only when...
```

Treat the approved information architecture as adaptable. A page introduction, section, table, example, or callout may satisfy one or several checklist content items. Combine overlapping guidance instead of repeating it, and split dense modules when that makes decisions easier to find. When Do/Don't is included, place it last as the visual summary rather than using it to replace earlier usage guidance.

## Anatomy

Use an annotated component specimen only when parts, slots, or relationships clarify use.

- Place a live component specimen at the left or center.
- Label meaningful regions around it.
- Connect labels to parts with restrained vectors.
- Add a short decision note when anatomy affects configuration.
- Do not create anatomy merely to label obvious decoration.

## Comparison grids

Base grid:

- `Grid` width `2218`, vertical Auto Layout;
- header background: the neutral surface color (`#fbfbfb` fallback), horizontal padding `32`, vertical padding `16`, column gap `24`;
- data rows use horizontal and vertical padding `32`, column gap `24`, centered alignment;
- columns flex equally unless the example column needs more width;
- row height is content driven, with similar rows visually aligned.

Implement the column gap as actual Auto Layout `itemSpacing`; do not rely on adjacent calculated widths with a zero gap. When `Appearance` contains a fixed-width live instance, place it inside its own fixed-width Appearance cell or stage. Keep the instance at its source dimensions, center or deliberately align it inside that cell, and reserve at least `24` px of clear space before the next text column. The Appearance cell—not the instance itself—owns the table column width. Validate Default and widest action/swipe states at screenshot level because node bounds can be technically valid while the rendered component still touches or covers adjacent guidance.

Choose the smallest useful table:

- three columns: `Name`, `Appearance`, `Usage`;
- four columns: `Name`, `Appearance`, `Usage`, `Avoid`;
- larger matrices only when compact comparison materially improves selection.

### Type, style, and pattern

For each row:

- name the option or family member;
- show a live instance in Appearance;
- state one clear selection rule;
- add concrete contexts and anti-patterns when the tradeoff matters.

If types have substantially different structures, document them as related components instead of presenting them as interchangeable variants.

### Size

Recommended columns:

- `Size`
- `Appearance`
- `Usage`
- `Height`
- `Padding`
- `Icon`
- `Label`

Show the live component at each meaningful size and explain the context. Smaller operation sizes are allowed when context supports them; document effective hit area separately when visual size is under `44 × 44`.

### Size and state matrices

When rendered differences matter, include:

- `Size`
- `State`
- `Appearance`
- `Height`
- `Usage`
- `Avoid`

Do not replace visual comparison with text-only specifications. Do not create unused matrix combinations merely to fill the table.

## Real examples

Use a three- or four-column grid for platform, placement, or scenario examples:

- first column: scenario name;
- middle column: realistic composed UI example;
- last column: decision guidance.

For mobile examples, constrain the composition to a realistic device-sized frame rather than stretching it to table width.

When examples already exist:

- clone the real example container or live instances rather than rebuilding them from rectangles and text;
- preserve overrides, nested labels, badges, roles, selection state, dividers, and action copy;
- populate named example content through the live instance's actual text properties or bound text-layer overrides so the rendered component—not its caption—demonstrates the rule;
- immediately restore cloned live instances to their observed source width and height;
- set cloned instance horizontal and vertical sizing to fixed so a wide cell cannot stretch it;
- keep the component's internal layout read-only;
- fix documentation wrappers around the example, not fixed-height frames inside the live component;
- never place a documentation-copy overlay above the component, detach a replica, or add an unrelated text layer to simulate component content;
- when source fonts are unavailable, first try an available compatible font override on the instance's bound text layer, then write and read back the real text property. If the real instance still cannot be authored, stop and ask the designer to enable the font or provide an authored instance;
- place large compositions in a neutral example frame using the neutral surface and border colors, radius `12`, padding around `24`, and centered alignment;
- keep adjacent components out of the main examples unless clearly labeled as a related pattern.

Suggested headers:

- `Scenario`
- `Example`
- `Usage`

## Guideline cards

Use Do/Don't cards for behavior, content, and accessibility rules that benefit from a visual contrast.

Container:

- horizontal Auto Layout with gap `64`;
- two equal columns;
- card width about `1077`, content-driven height;
- white fill, border color, radius `12`, padding `20`, gap `12`;
- subtle shadow similar to `0 12 8 rgba(16,24,40,.03)` and `0 4 3 rgba(16,24,40,.08)`.

Card header:

- status icon at `24`: the file's check icon for Do and cross icon for Don't. If the file has none, use a `24 × 24` circle filled with the file's success or critical color (`#12B76A` / `#F04438` fallback);
- `Do` or `Don't`, Semi Bold `18`, line height `28`.

Guideline item:

- neutral example fill (the neutral surface color), radius `12`, horizontal padding `17`, vertical padding `14`;
- inner-row gap `12`;
- status icon, using the same icon or circle fallback as the card header;
- bounded live-example area;
- divider;
- a short caption stating the rule shown.

Make the correct and incorrect examples demonstrate different behavior or context—not only different variants, intents, or colors. Use surrounding UI, external labels, stacked examples, modal/page contrast, or state callouts. Stack multiple row behaviors vertically instead of forcing a long horizontal strip.
A warning-colored container or negative caption does not make a normal instance a Don't. The example itself or its surrounding context must visibly show the incorrect state, behavior, layout, or placement.
Keep the caption one-to-one with the visible evidence; do not claim wrapping, detachment, misplaced metadata, or another failure the visual does not show.

## Writing and visual checklist

Before finishing, verify:

- the page title, overview, frame name, and section copy all refer to the documented component;
- no stale language remains from the source frame used as a template;
- all content is in clear English, and every decision-bearing cell and guideline caption—including Design Decision, Use When, Usage, Avoid, and Do/Don't—states a concrete rule;
- every section answers a real decision question;
- every applicable checklist content item has an identifiable placement even when several items share one module;
- the documentation is comprehensive enough to use the component correctly without becoming an inventory or a wall of repeated prose;
- table rows use concrete contexts rather than generic adjectives;
- identical guidance may be reused across rows when the same rule applies; do not create artificial distinctions merely to avoid repetition;
- `Usage` and `Avoid` both appear where a meaningful tradeoff exists;
- size, state, style, or variant comparisons include live Appearance examples when rendering affects selection;
- generated examples do not replace available live instances with fake or mock rows;
- captions and live instances contain the same named example values; default placeholder copy is not left inside a supposedly populated example;
- example copy is stored in actual instance text properties or bound text overrides, never in an overlay, detached replica, or unrelated text layer;
- cloned instances retain source dimensions, sizing behavior, and overrides;
- every comparison grid uses real column gutters, and each fixed-width live instance sits inside an Appearance cell wide enough to prevent contact with adjacent text;
- related components are not mixed into main examples;
- text nodes have visible height and rows remain content driven;
- examples, trailing actions, labels, and toggles remain inside their containers;
- Do/Don't visuals communicate the stated rule at screenshot level;
- each Don't screenshot contains visible incorrect evidence; color treatment and warning copy alone do not count;
- each Do/Don't caption describes only the behavior or context shown in that card;
- Do/Don't is the final content section when included;
- no generated node is named `mock`, `fake`, or `placeholder` unless explicitly marked as a draft;
- fonts, colors, and documentation components come from the file wherever it provides them, with fallbacks used only for gaps;
- screenshots of changed regions show no collapsed rows, clipping, overflow, overlap, missing instances, or right-edge collisions.
