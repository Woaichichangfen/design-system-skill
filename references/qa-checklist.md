# Component QA Checklist

Use this reference to audit an existing or nearly finished Figma component against this skill's QA checklist. It is not a component-building recipe. It works with any design system; where it names a convention (for example property order or `PrimaryContrast`), apply it only when the file follows or claims that convention.

## Contents

- Review defaults
- Finding model
- Part 1: Research and naming
- Part 2: Historical use cases
- Part 3: Evaluation and vetoes
- Part 4: Component model
- Part 5: Construction quality
- Part 6: Ready-to-Dev readiness
- Pass and escalation rules

## Review defaults

- Inspect the selected component or component set, its variants, relevant nested components, nearby examples, and representative live instances.
- Treat Mobile as the default platform. Require Web/Desktop hover, keyboard focus, and other desktop behavior only when the component or documentation explicitly claims those platforms.
- Detect the file's token setup once, in the first batched read: local variables, local styles, and bindings to library variables or styles. Use the result for `P5-03`–`P5-06`.
- Judge the observable artifact. For process steps that cannot be reconstructed from the finished component, pass when there is no visible contradiction. Do not demand research logs, implementation confirmation, owner records, or token-report receipts.
- Prefer a concrete pass over speculative criticism. Create a finding only when the issue is visible, structurally inspectable, supported by nearby usage context, or explicitly contradicted by source documentation.
- Do not require every possible state, property, or documentation section. Require only what the component's actual scenarios need.
- During QA, do not move or modify variants, component properties, tokens, Auto Layout, component descriptions, internal layers, styles, examples, screens, or live instances. The only permitted writes are the QA Board cards and pins defined in `qa-board-workflow.md`.

Use these validation types:

- `Inspect`: determine from node structure, properties, variables, styles, dimensions, or rendered variants.
- `Context`: determine from nearby examples, live instances, product screens, or the designer's explanation.
- `Document`: determine from existing descriptions or documentation.
- `Reference`: compare with a known library component, platform guideline, or approved token/style.

## Finding model

For every failed check, record:

- checklist ID;
- affected node and scope;
- observed condition;
- expected condition;
- validation type;
- severity and category;
- review round.

Use the default severity below unless context clearly raises or lowers risk. Follow the severity and lifecycle definitions in `qa-board-workflow.md`.

## Part 1: Research and naming

| ID | Check | Pass condition | Finding trigger and default | Category |
|---|---|---|---|---|
| `P1-01` | Common practice and accurate naming (`Context`, `Reference`) | Name matches the component's recognizable role and does not promise behavior it lacks. | Clear semantic mismatch or misleading name: Major. If multiple names remain plausible: Question. | Content |
| `P1-02` | Existing DS overlap (`Inspect`, `Reference`) | No obvious semantic duplicate, or the distinction is clear. | Existing component has the same role without a defensible difference: Blocker. | Development |
| `P1-03` | Component purpose and boundary (`Context`, `Document`) | What it is, the problem it solves, when to use it, and when not to use it can be stated from the artifact or context. | Core usage remains ambiguous: Major. Missing prose alone becomes Metadata for documentation. | Content |
| `P1-04` | Build/extend/reuse decision (`Reference`) | The result does not visibly duplicate a reusable library solution. | Flag only an explicit contradiction or obvious reinvention; otherwise pass. | Development |
| `P1-05` | Research and reference links (`Document`) | Existing references do not contradict the delivered component. | Do not require evidence that HIG, Material, or competitors were searched. Flag only stale or contradictory references: Metadata or Major by impact. | Content |

## Part 2: Historical use cases

| ID | Check | Pass condition | Finding trigger and default | Category |
|---|---|---|---|---|
| `P2-01` | Main business scenarios (`Context`) | Variants and composition support the main observed use cases. | A common live scenario cannot be represented: Major. | Development |
| `P2-02` | Content range (`Inspect`, `Context`) | Representative short, long, empty, and localized content behaves predictably where applicable. | Visible clipping, collision, or unstable layout in a realistic case: Major. | Content |
| `P2-03` | Special states (`Context`) | States needed by observed workflows exist or are intentionally handled outside the component. | A main workflow has no viable state or behavior: Major. | Interaction |
| `P2-04` | Platform differences (`Context`, `Document`) | Mobile behavior is coherent; iOS/Android differences are represented only when meaningful. | Known platform-specific behavior is contradicted or incorrectly merged: Major. | Interaction |
| `P2-05` | Related child components (`Inspect`) | Reusable sub-parts are reused or separated when they have independent maintenance value. | Repeated or shared parts are needlessly rebuilt and cause inconsistency: Major. | Development |
| `P2-06` | Historical solution decisions (`Document`, `Context`) | No visible regression or unexplained inconsistency against current usage. | Do not require a written good/bad/keep/merge/deprecate analysis. Flag only an observed regression or contradiction. | Development |
| `P2-07` | Componentization threshold (`Inspect`) | Frames become components only when reuse or maintenance value exists. | One-off presentation fragments create meaningless component or variant complexity: Minor or Major. | Development |

## Part 3: Evaluation and vetoes

Review these quality dimensions as a decision model, not as a demand for separate artifacts.

| ID | Dimension | Pass condition | Finding trigger and default | Category |
|---|---|---|---|---|
| `P3-01` | User understanding and discoverability | Meaning and available action are understandable in representative context. | Component is easily confused with another role or hides a necessary action: Major. | Interaction |
| `P3-02` | Efficiency and feedback | Main action path is direct and exposes timely state feedback. | Avoidable steps, repeated mis-tap risk, or missing feedback: Major. | Interaction |
| `P3-03` | DS/platform consistency | Component follows current DS and claimed platform conventions unless a difference is intentional. | Unexplained special rule or convention mismatch: Major. | Development |
| `P3-04` | Scenario and content coverage | Main and important boundary cases are supported without variant explosion. | Design works only for one ideal case: Major. | Development |
| `P3-05` | Accessibility | Meaning, operation, target size, contrast, and assistive-state exposure are viable. | Failure severity follows `P5-19` through `P5-23`; a core inaccessible interaction can be Blocker. | Accessibility |
| `P3-06` | Responsive stability | Width, font, and content changes have a stable layout response. | Main use case clips, overlaps, or requires fragile fixed positioning: Major or Blocker. | Development |
| `P3-07` | Development and maintenance | API, structure, tokens, and properties are comprehensible and reusable. | Large special-case burden, duplicated logic, detached content, or unmaintainable structure: Major. | Development |
| `P3-08` | Extensibility | New realistic cases fit a limited, coherent property model. | Each case requires another bespoke variant or conflicting switch: Major. | Development |
| `P3-09` | Migration risk | Existing usage can move to the component without silent semantic or layout regressions. | Known common instance would break or change meaning: Major. | Development |

The following are veto checks. Apply `Blocker` only when the violation is clear, not when evidence is merely unavailable.

| ID | Veto | Blocker condition | Category |
|---|---|---|---|
| `VETO-01` | Core accessibility | A core interaction cannot be understood or operated accessibly and has no viable alternative. | Accessibility |
| `VETO-02` | Layout implementation | The component cannot remain stable with Auto Layout or a maintainable development layout. | Development |
| `VETO-03` | Semantic duplication | It duplicates an existing DS component without a clear semantic or behavioral distinction. | Development |
| `VETO-04` | Unmaintainable structure | It depends on screenshot UI, an absolute-positioned background, or another essential special structure that cannot be maintained. | Development |
| `VETO-05` | Property model | The component requires many conflicting, redundant, or mutually invalid properties to function. | Development |

## Part 4: Component model

| ID | Check | Pass condition | Finding trigger and default | Category |
|---|---|---|---|---|
| `P4-01` | Anatomy | Required and optional content, leading/trailing regions, label, supporting text, badge, repeated items, and slots are identifiable where relevant. | A meaningful region has no stable ownership or configuration path: Major. | Development |
| `P4-02` | Repeated content and Slot | Variable-length Menu, Form, or List content uses a slot/composition model when appropriate. | Parent encodes repeated content as `Item 1`, `Item 2`, `Show Item 4`, or equivalent boolean expansion: Major; Blocker if foundational. | Development |
| `P4-03` | Type boundary | Types represent structural or usage differences; substantially different structures are separate components. | One set combines incompatible structures and exposes confusing property subsets: Major. | Development |
| `P4-04` | State coverage | Mobile includes Default and only the interactive states its actual behavior requires, commonly Pressed and Disabled. | Required workflow state is absent or semantically incorrect: Major. Do not require Hover or keyboard Focus by default. | Interaction |
| `P4-05` | Optional states | Selected, Error, Read-only, Expanded/Collapsed, and similar states exist only where business behavior needs them. | Missing required optional state: Major. Unused matrix-filling state: Minor. | Interaction |
| `P4-06` | Loading model | Loading preserves intent, hierarchy, and size; replaces relevant content/icon with a loading indicator when used; prevents repeat action; does not look Disabled. | Obvious size jump, disabled styling, repeat-action ambiguity, or conflicting duplicate loading controls: Major. | Interaction |
| `P4-07` | Loading necessity | Loading is included only when relevant and may be content replacement, icon replacement, slot state, or an already coherent implementation. | Do not require a Loading property. Do not fail `State=Loading` by itself; flag only a visible conflict or redundant model. | Interaction |
| `P4-08` | Property relevance | Intent, Hierarchy, Size, State, Alignment, Width, Platform, content, contrast, and behavior axes exist only when supported by real cases. | Unused or scenario-free axis: Minor; many such axes: Major. | Development |
| `P4-09` | Combination uniqueness | Each variant property combination is unique. | Duplicate combination: Major. | Development |
| `P4-10` | Property compatibility | Properties do not conflict or create important invalid combinations. | Conflicting or redundant property logic: Major; foundational complexity: Blocker. | Development |
| `P4-11` | Boolean naming | Boolean display names use CamelCase and an ASCII question mark, such as `LeadingItem?`. | Naming-only mismatch: Metadata. | Development |
| `P4-12` | Intent semantics | Brand, Neutral, Critical, Success, Warning, and other intents express meaning, risk, or outcome—not importance. | Intent is used as visual hierarchy or changes action meaning incorrectly: Major. | Content |
| `P4-13` | State vs Intent | State Error/Success describes current component state; Intent Critical/Success describes semantic risk or result. | The two axes overlap or contradict each other: Major. | Development |
| `P4-14` | Hierarchy semantics | Primary, Secondary, Outline, and Tertiary express emphasis. Representative context does not overuse Primary. | Hierarchy is semantically reversed or multiple actions claim unjustified primacy: Major. | Content |
| `P4-15` | Important action size | Important mobile actions normally use about 48 px; compact controls may legitimately be smaller. | Clearly important control is undersized or hard to operate: Major. If importance is uncertain: Question, not failure. | Accessibility |
| `P4-16` | Small control hit area | Visual controls under `44 × 44` retain an effective target of at least `44 × 44`, and adjacent targets do not overlap. | Target is clearly too small or overlapping: Major. Smaller visual operation sizes are allowed when hit area remains valid. | Accessibility |
| `P4-17` | Defaults and Preferred Values | Default values represent the most common safe case; instance-swap Preferred Values are relevant, current, and intentionally scoped. | Misleading default that creates incorrect normal usage: Major. Missing or noisy Preferred Values: Minor or Metadata. | Development |

## Part 5: Construction quality

| ID | Check | Pass condition | Finding trigger and default | Category |
|---|---|---|---|---|
| `P5-01` | Existing resources | Existing subcomponents, icons, semantic colors, typography, spacing, radius, and effects are reused when suitable. | Clear duplicate or inconsistent local replacement: Major. Do not require a search log. | Development |
| `P5-02` | Build order | Final structure does not show dependencies that were built in an unstable or circular way. | Do not infer or enforce the historical build order unless the artifact exposes a concrete dependency problem. | Development |
| `P5-03` | Semantic token binding | Background, content, border, spacing, radius, typography, and effects use the correct semantic token where one exists. Brand tokens appear only in approved brand-related components or contexts. | Wrong semantic binding: Major. Same-value/wrong-purpose binding still fails. | Development |
| `P5-04` | Primitive and hardcoded values | Primitive colors and raw dimensions are absent unless they are approved aliases or no semantic token exists. | Unapproved primitive or hardcode: Major; isolated low-risk value: Minor. | Development |
| `P5-05` | Disabled styling | Disabled appearance is not simulated only with arbitrary manual opacity. | Manual opacity replaces the approved semantic treatment: Major. | Accessibility |
| `P5-06` | Missing-token reporting | No explicit evidence shows that a known missing token was silently ignored. | Do not demand proof of reporting. If a missing token is discovered, raise a Question or Metadata item for the DS owner. | Development |
| `P5-07` | Auto Layout | Maintainable component structure uses Auto Layout for structural relationships. | Essential layout relies on unmanaged positioning: Major; inability to implement stably: Blocker. | Development |
| `P5-08` | Internal UI and background | Internal UI is not a screenshot; background is not an absolute rectangle used to fake the container. | Clear dependency: Blocker. Nonessential leftover: Major. | Development |
| `P5-09` | Detach, shadow, and hardcode hygiene | Reusable instances remain attached; text has no inappropriate direct shadow; available tokens are not duplicated manually. | Concrete violation: Major or Minor by reach. | Development |
| `P5-10` | Component-level layer names | Control label and leading/trailing regions use clear, consistent names; `_Control label`, `_Leading items`, and `_Trailing items` are preferred where applicable. | Ambiguous or misleading layer ownership: Minor; blocks use/maintenance: Major. | Development |
| `P5-11` | Property order | Axes follow: Type/Style, Intent, Hierarchy, Size, State, Direction/Alignment/Width, booleans, text, instance swaps, slots; absent groups are skipped. | Ordering-only mismatch: Metadata. | Development |
| `P5-12` | PrimaryContrast | It adapts surface/content contrast for the background without changing hierarchy. ON uses the approved high-contrast/NeutralContrast gray treatment; OFF uses the regular white or other approved background treatment. | Changes semantic hierarchy, reverses the intended treatment, or creates insufficient contrast: Major. Naming-only issue: Metadata. | Accessibility |
| `P5-13` | Exposed nested instances | Top-level selection provides common label, visibility, swap, and slot controls needed for normal configuration, either through direct component properties or an exposed nested instance. | Common task requires unnecessary deep select: Major or Minor. | Development |
| `P5-14` | Internal exposure boundary | Tokens, icon color/size, padding, radius, internal layout, and child internal state are not exposed as consumer-facing controls. | Internal implementation leaks into the API: Major. | Development |
| `P5-15` | Content field rules | Relevant fields have a discernible required/optional rule, length behavior, wrapping/truncation, line limit, and empty handling. Important action labels do not truncate. | Main content can enter an undefined or destructive layout state: Major. Missing documentation only: Metadata. | Content |
| `P5-16` | Content stress cases | Short text, long text, longer translated text, empty value, larger text, and RTL are handled where relevant. Leading/trailing regions and directional icons remain semantically correct in RTL. | Reproducible clipping, collision, loss of meaning, reversed direction, or inappropriate font shrinking: Major. | Content |
| `P5-17` | Responsive contract | Relevant min/max width or height, Hug/Fill, long-content, small-screen, orientation, and keyboard behavior are coherent. | Fixed size or undefined wrapping causes realistic failure: Major. | Development |
| `P5-18` | Responsive priority | Under pressure, core content is preserved before optional icons, size changes, vertical reflow, menu overflow, and final non-core truncation. | Component truncates core content, leaves screen bounds, or wraps without a rule: Major. | Interaction |
| `P5-19` | Accessible name | Icon-only interactive components expose a meaningful accessible name. | Missing name on a core action: Major; systemic in core navigation: Blocker. | Accessibility |
| `P5-20` | Nonvisual state meaning | Status does not rely on color, icon, gesture, or hover alone; Disabled, Loading, and Error remain distinguishable to assistive technology where present. | Core state or action has no nonvisual equivalent: Major or Blocker. | Accessibility |
| `P5-21` | Gesture alternative | Swipe, long press, and similar gestures have an alternative entry where needed. | Core operation is gesture-only: Major. | Accessibility |
| `P5-22` | Larger text | Supported text enlargement does not clip essential content. | Reproducible essential-content clipping: Major. | Accessibility |
| `P5-23` | Contrast and themes | Relevant light/dark and background contexts retain sufficient contrast. | Core content or action is unreadable: Major or Blocker. | Accessibility |
| `P5-24` | Legacy/platform imports | Reused legacy or platform components are checked for Auto Layout, absolute backgrounds, image UI, detached instances, hardcodes, typography, external dependencies, current tokens/names, and platform behavior. Treat unapproved legacy/external components as references rather than foundations for new DS components. | Any concrete inherited violation uses the matching rule above. Do not require a migration audit record. | Development |

For `P5-03`–`P5-06`, scale the check to the token setup detected in the first read:

- **No token system** (no local or library variables or styles are used by the component or file): do not create a finding per hardcoded value. Create at most one `Metadata` card on the component set noting that values are hardcoded and that adopting variables would make the component easier to maintain. Do not fail `P5-03` or `P5-04` otherwise.
- **Partial token system** (some variables or styles exist): flag a hardcoded or primitive value only when a matching semantic variable or style already exists for that purpose. Group repeated instances of the same gap into one card.
- **Full token system**: apply `P5-03`–`P5-06` as written.

For `P5-13`, inspect the primary child instance's `isExposedInstance` value and, when reviewing a live parent instance, its `exposedInstances` list. `componentPropertyDefinitions` and `componentPropertyReferences` alone are insufficient evidence that a nested instance is not exposed. Do not require an additional `INSTANCE_SWAP` property when the exposed nested instance already provides the intended top-level configuration path.

## Part 6: Ready-to-Dev readiness

Initial QA evaluates whether the component can support documentation; it does not require every document section to exist already. Treat missing or stale prose as `Metadata` unless it hides a component-level defect.

### Documentation content inventory

Treat these items as the documentation content baseline, not as mandatory standalone sections. Before generation, evaluate every item as `Covered` or `Omit` and name the placement of every covered item; show the complete evaluation to the designer:

1. Overview
2. Anatomy
3. When to use
4. When not to use
5. Type
6. Intent / Hierarchy
7. Size
8. State
9. Properties
10. Content Rules
11. Responsive
12. Accessibility
13. Token Mapping
14. iOS / Android differences
15. Do / Don't

For complex components, also evaluate Slot, Behavior, Property Compatibility, Developer API Mapping, and Migration. Covered items may appear in the page introduction, a dedicated or shared section, a table, an example, or a callout. Several items may share one placement when their guidance remains clear and non-repetitive. Use `Omit` only when the topic is genuinely inapplicable or source information is unavailable. Do not create empty sections or record `N/A`. Explain every omission and the full placement map to the designer and obtain approval before generation. Place Do / Don't last when it is included as a visual summary. Judge completeness by usable decision coverage, not section count or word count.

### Delivery checks

| ID | Check | QA interpretation |
|---|---|---|
| `P6-01` | Structure | Covered by `P4-01`–`P4-03` and `P5-07`–`P5-10`. |
| `P6-02` | Properties | Covered by `P4-08`–`P4-13`, `P4-17`, and `P5-11`–`P5-14`. Include defaults, unique combinations, invalid combinations, loading coherence, PrimaryContrast, Preferred Values, and exposed nested instances. |
| `P6-03` | Tokens | Covered by `P5-03`–`P5-06` and `P5-23`. |
| `P6-04` | Content and layout | Covered by `P2-02`, `P4-06`, and `P5-15`–`P5-18`. |
| `P6-05` | Accessibility | Covered by `P4-15`–`P4-16` and `P5-19`–`P5-23`. |
| `P6-06` | Platform difference | Flag an explicit unresolved difference; otherwise pass. |
| `P6-07` | Development feasibility | Flag explicit evidence that the component cannot be implemented; do not require proof of developer confirmation. |
| `P6-08` | Owner, date, and version | Carry known values into documentation. Missing records do not block QA and need no QA card unless the designer asks for release governance. |

## Pass and escalation rules

- Pass a check when there is no obvious error and no reliable contradictory evidence.
- Do not create a QA card for a pass.
- Ask a focused question when business importance, platform scope, or intended behavior materially changes the judgment.
- Apply a Blocker only to a clear veto or equivalent release-stopping defect.
- Let the designer explicitly accept a Major when the tradeoff is intentional. Record it as `Accepted`; do not silently downgrade it.
- Carry naming, description, property ordering, and documentation gaps into the human-approved documentation-preparation gate. Do not change them during QA.
- Report both the blocking result and the reviewed scope in chat so a no-finding pass does not look like an unperformed review.
