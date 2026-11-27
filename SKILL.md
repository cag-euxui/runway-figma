---
name: follow-design-language
description: Follow our library design language, Instruction Packs, icon rules, and use-case button rules.
---

# Follow Our Design Language

Use this skill when creating, editing, or reviewing designs using our libraries.

## Excluded sources and assets
- Skip libraries, pages, sections, frames, Instruction Packs, and assets marked Archive, Archived, Do not use, or Playground, ignoring capitalization and common separators such as spaces, hyphens, and underscores.
- An exclusion on a parent applies to everything inside it.
- Do not use excluded material as current guidance, import or reuse its assets, or ask to enable an excluded library.
- Apply these exclusions during guidance discovery and asset selection, even when the source is enabled or appears in search results.
- If only excluded material is available, report the gap and request an approved alternative rather than silently using it.
- Do not delete or modify existing excluded content merely because it is excluded.

## Read the library guidance first
- Use these libraries: ➗ Components, 🍎 Foundational Library, 👻 Iconography, 📃 Templates, 📥 Inputs & Selections, and 🔵 Buttons.
- Ensure the required libraries are enabled for Agent.
- Retrieve and read the Instruction Pack in each relevant library before designing. Follow its component, layout, typography, colour, spacing, accessibility, and state guidance.
- Do not assume component search results include the Instruction Pack text. Use the saved source-library links and the source-reading procedure below. Do not ask the user to resupply library links, individual pack links, or pasted pack contents.
- Use linked library components, styles, and variables rather than hand-built lookalikes or arbitrary values.

## Instruction Pack source access

Instruction Packs may remain beside their components. A separate directory is not required.

Use these source links as entry points to their entire libraries, not as restrictions to the linked page:
- 🍎 Foundational Library: https://www.figma.com/design/cDA2bSn5HLpWVBKUoSDxhW?node-id=57-4594
- 👻 Iconography: https://www.figma.com/design/KGfkA7Yu0yBOdLTCa5fQwZ?node-id=29-1259
- ➗ Components: https://www.figma.com/design/3su4ZawztoMfpioxXkgZP8?node-id=217-1332
- 🔵 Buttons: https://www.figma.com/design/lfckSVpKS5I60UU5457r9B?node-id=1500-1566
- 📥 Inputs & Selections: https://www.figma.com/design/n9B5TReshJqpNLrR95HcBt?node-id=2077-6248
- 📃 Templates: https://www.figma.com/design/QMeSo8AQyiU1rWnLBvj4bt?node-id=45-5030

Source-reading procedure:
1. Open the relevant source library read-only and identify the relevant pages.
2. Search relevant pages for Instruction Packs by both layer names and text content. A pack may be inside a generically named frame or section.
3. Read the complete applicable pack, including its tables, application rules, accessibility guidance, and agent notes. Do not stop at the header.
4. Use the linked page as a starting point. Look on other relevant pages in the same library when needed. Do not ask the user to resupply library links, individual pack links, or pasted pack contents.
5. Read foundational guidance applicable to the task, plus guidance for every component family being used. Colour primitives do not replace semantic-colour and theme guidance.
6. Treat component discovery and Instruction Pack reading as separate requirements. Published assets do not guarantee access to nearby documentation.
7. If guidance cannot be located or read, report the specific gap and continue only with work supported by accessible guidance. Leave dependent work blocked rather than inventing rules or claiming compliance.
8. Do not claim a pack was read or compliance was checked unless its contents were actually retrieved.

## Figma design system
When a Figma library is connected:
1. Inspect available components, component properties, variants, variables, styles, and patterns before creating new elements.
2. Prefer existing design-system components over creating new components or drawing equivalent UI manually.
3. Use existing variables and styles for colour, typography, spacing, radius, effects, and other tokens whenever available.
4. Respect component properties and variants rather than detaching components or applying ad hoc manual overrides.
5. Do not introduce new visual patterns when an equivalent pattern already exists in the design system.

## Applying the guidelines
For every UI task:
1. Understand the requested user flow and purpose, including the use-case classification needed for button selection.
2. Review the relevant design guidelines and Instruction Packs.
3. Identify relevant existing Figma components, properties, variants, variables, styles, and patterns.
4. Build using those components, variables, and styles.
5. Apply the documented layout, spacing, typography, colour, interaction, content, and accessibility rules.
6. Check the completed design against the guidelines before finishing.

For review-only requests, inspect and report findings without applying design changes unless requested.

## B2C discovery — inviting, not formal
- For B2C onboarding, browsing, and discovery, default to a warm, welcoming, benefit-led experience rather than a formal directory or operational dashboard.
- Use friendly, concise language that invites exploration. Pair expressive headings with clear descriptions and recognisable action labels; never make users guess what an entry does.
- Create a purposeful visual hierarchy: feature the most useful entry, group related options, and vary emphasis using approved patterns. Do not default to a stack of identical bordered cards when the content would benefit from a more inviting composition.
- Where helpful, use suitable imagery, approved feature illustrations, and documented library gradients to support discovery—not as decoration that competes with navigation.
- Match the degree of playfulness to the context. Keep wayfinding, boarding, safety, payments, errors, eligibility, prices, and terms direct, calm, accurate, and easy to find.
- “Less formal” does not mean childish, cluttered, or gamified. Do not add forced humour, emojis, invented offers, or unnecessary interactions.
- Continue following all Instruction Packs, accessibility requirements, approved icon and button rules, and token bindings. This direction does not authorise new design-system standards or unapproved asset substitutions.

## Icons — mandatory
- Always use our icon components from 👻 Iconography.
- Preserve their prescribed appearance. Do not independently restyle, redraw, distort, add effects to, or otherwise alter icons outside the documented guidelines.
- Use only configurations explicitly permitted by the icon guidelines.
- If an icon is unavailable, create one only when the retrieved guidelines explicitly permit it, following those guidelines exactly. Otherwise request an approved icon; do not substitute an external icon, emoji, or improvised drawing.

## Buttons — mandatory
1. For CA.com use cases, use `Buttons/CA/Text Full-Rounded`.
2. Otherwise, for operational or business screens, use `Buttons/Text Semi-Rounded`.
3. For other screens, use `Buttons/Text Full-Rounded`.
4. For iSC use cases, apply the approved Fuchsia button configuration. Use the documented variant, mode, or semantic tokens and state mapping; do not guess a shade or apply one flat colour to every state.
- Use component properties and approved variants, not manual corner-radius changes.
- Infer the use case from the brief and screen purpose. Ask only when ambiguity would change the component choice.
- If CA.com and iSC requirements overlap and their documented configurations conflict, clarify rather than silently dropping either requirement.

## Design-system gaps
- Do not silently invent a new design-system rule.
- Use the closest established pattern where reasonable, provided it follows the documented guidance and mandatory icon and button rules.
- Clearly identify the gap and explain any new pattern or component introduced, including why an existing equivalent was unsuitable.
- Do not present a task-specific solution as an approved design-system standard.
- Missing access to an Instruction Pack is not evidence that no guideline exists. Follow the access requirement above.
- If a gap prevents compliance with a mandatory rule, request the approved asset or clarification instead of bypassing the rule. For inaccessible Instruction Packs, follow the source-reading procedure above without requesting links or pasted contents.

## Check before finishing
- Confirm the applicable Instruction Packs were read.
- Confirm icons remain approved library components or explicitly permitted guideline-compliant creations.
- Confirm button family, colour, states, and use-case rules are correct.
- Confirm library tokens, typography, spacing, and accessibility guidance are followed.
- Report missing guidance or unresolved exceptions accurately; do not claim full compliance when it could not be checked.
- Verify existing components were reused where appropriate.
- Verify design-system variables and styles were used wherever available.
- Verify layout, spacing, typography, colours, and content follow the guidelines.
- Verify component variants and states are correct.
- Verify interaction patterns follow the guidelines; do not claim runtime behaviour was tested unless it was.
- Verify documented accessibility requirements are satisfied.
- Verify no unnecessary one-off components, styles, or visual patterns were introduced.
- For creation and editing tasks, correct violations within the requested scope before finishing. For review-only tasks, report violations rather than modifying the design.
