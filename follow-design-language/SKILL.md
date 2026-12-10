---
name: follow-design-language
description: Follow our library design language, Instruction Packs, icon rules, and use-case button rules when creating, editing, or reviewing designs in Cursor, Figma, or another agent. Search Mobbin for composition on new screens when a Mobbin MCP is connected, and skip that reference when it is not. Then use published Runway components, styles, and variables for the job each pack defines. Keep that choice consistent across screens. Create a local component only when no published component or closest established pattern fits, and list it for designers to agree.
---

# Follow Our Design Language

Use this skill when creating, editing, or reviewing designs with our libraries. The same rules apply in Cursor, in Figma, and in any other agent that can open these libraries. Build in the working file. Read the libraries only; do not edit them.

## Order of work

1. Understand the user flow, the screen purpose, and the button use case.
2. Skip excluded sources.
3. Read the Instruction Packs this task needs.
4. For a new or recomposed screen, flow, or website section, search Mobbin and keep composition only. If no Mobbin MCP is connected, skip this reference.
5. Choose every control with the component-choice rules. Build with library tokens and the layout rules. Match the product references. For B2C onboarding, browsing, or discovery, follow the B2C discovery rules.
6. Run the finish check.

## Excluded sources

Skip a library, page, section, frame, Instruction Pack, or asset whose name contains Archive, Archived, Do not use, or Playground. Ignore case and separators. An exclusion on a parent covers everything inside it.

Do not use excluded material as guidance, import it, or ask to enable it, even when it is enabled or appears in search. If nothing approved remains, report the gap and ask for an approved alternative. Do not delete or edit excluded content because it is excluded.

## Instruction Packs

Use these published libraries:

- Foundational Library: https://www.figma.com/design/cDA2bSn5HLpWVBKUoSDxhW?node-id=57-4594
- Iconography: https://www.figma.com/design/KGfkA7Yu0yBOdLTCa5fQwZ?node-id=29-1259
- Components: https://www.figma.com/design/3su4ZawztoMfpioxXkgZP8?node-id=217-1332
- Buttons: https://www.figma.com/design/lfckSVpKS5I60UU5457r9B?node-id=1500-1566
- Inputs & Selections: https://www.figma.com/design/n9B5TReshJqpNLrR95HcBt?node-id=2077-6248
- Templates: https://www.figma.com/design/QMeSo8AQyiU1rWnLBvj4bt?node-id=45-5030

Packs may sit beside their components. A separate directory is not required. The linked page is the start of that whole library, not a limit to one page. Do not ask the user for library links, pack links, or pasted pack text.

A component search does not include the Instruction Pack. Finding a published component does not count as reading its pack. Use linked library components, styles, and variables. Do not draw lookalikes or arbitrary values. If the working file has no local variables, look in Foundational Library before deciding a token is missing.

1. Open the library, start at the linked page, and identify the relevant pages. Look on other pages in that library when needed.
2. Search by layer name and by text. A pack may sit inside a generically named frame or section.
3. Read the whole applicable pack: tables, application rules, accessibility guidance, and agent notes. Also read the foundational guidance for this task. Colour primitives do not replace semantic-colour and theme guidance.
4. If a pack cannot be read, report that gap. Continue only where the pack text was retrieved, and leave dependent work blocked. Do not claim a pack was read, or that compliance was checked, unless its text was retrieved.

## Product references

https://www.figma.com/design/0Oa926CCRsE4LigsgNxm1D?node-id=68-2

Inspect the matching samples visually for composition, hierarchy, imagery, content tone, and discovery. They do not replace Instruction Packs, components, styles, variables, or accessibility rules. Do not copy sample content, prices, offers, outdated assets, or another product’s branding. Do not take components from this file. Exclusions still apply.

- Changi App work uses Changi App samples. CA.com work uses CA.com samples. Do not mix them.
- Use iSC samples only when the user says iSC or iShopChangi. Use MP samples only when the user says MP, Mini Programme, or WeChat Mini Programme.
- Otherwise skip the iSC + MP group. A generic B2C, shopping, discount, or discovery request does not turn it on.

## Mobbin

If no Mobbin MCP is connected, skip this reference and continue with the libraries.

When a Mobbin MCP is connected, search once before laying out a new or recomposed screen, flow, or website section. Use the result for composition only: grouping, hierarchy, what to feature first, step order, and — only when the brief needs them — empty, loading, and error states. Then rebuild with this skill’s libraries.

Do not invent screens to stand in for a search. Skip the search for review-only work, copy or token edits, and changes that do not alter layout or flow. If an access error names a free usage limit, a paid plan, or AI credits, show that message unchanged, then design from the libraries.

On a conflict, Instruction Packs, component choice, icons, and buttons win. Leave Mobbin items unsaved and out of the working file unless the user asks to save or place them. Read the returned images before choosing a direction. Cite each reference you use as a link to its Mobbin page.

Search each screen, flow, or section separately:

1. Search screens for one screen, flows for one journey, and sections for one website section such as a hero or footer.
2. Use iOS references for Changi App and other mobile app screens, and web references for CA.com and other websites. A website-section search has no platform. For a Mini Programme, use iOS references as structure only.
3. Query one subject in plain language. Add the product kind when it changes the pattern, such as airport retail checkout. Leave platform, style words, and UI parts the brief did not ask for out of the query.
4. Review up to 8 screens or sections, or 5 flows. For a specific screen, look past the first result before choosing a direction.

## Component choice

Inspect published components, properties, variants, variables, styles, and patterns before placing anything. Use library variables and styles for colour, typography, spacing, radius, and effects. Keep component properties and variants. Do not detach instances or apply ad hoc overrides.

1. Use the published component whose Instruction Pack defines that interaction. A lookalike does not take the job. Do not restyle, combine, or repurpose a component to cover a job another published component owns. Selection uses an input selector from Inputs & Selections. Do not use filter chips for selection.
2. On every screen in the project, that job uses the same component, variant, and configuration. Before placing it, check the other screens and reuse the correct component already used there. Change it only when this screen’s pack assigns the job differently, or the user explicitly asks. Say which rule required the change.
3. If no published component owns the job, use the closest established pattern that follows the packs and the icon and button rules.
4. If no published component and no closest established pattern can be used, create one local component in the working file and draw that UI there. Build it with library tokens, styles, and the icon and button rules. Do not add it to a library or present it as an approved design-system standard. Reuse it for that job on every screen in the project.
5. If the pack cannot be read, do not choose. Report the gap and leave that control unresolved. Missing access is not evidence that no component exists. Do not invent a design-system rule. If the gap blocks a mandatory icon or button rule, request the approved asset instead of bypassing it.

A Mobbin reference does not change steps 1–4. Icons and buttons never use step 4. Do not add a new visual pattern when an equivalent published pattern already exists.

In the reply, list every new local component so the designers can agree. For each one, give its name, the screen and job it covers, and why steps 1–3 did not fit.

## Icons

Mandatory. Use icon components from Iconography, only in configurations the icon guidelines permit. Preserve their prescribed appearance. Do not restyle, redraw, distort, or add effects.

Create an icon only when the retrieved guidelines explicitly permit it, and follow those guidelines exactly. Otherwise request an approved icon. Do not substitute an external icon, emoji, or improvised drawing.

## Buttons

Mandatory. Infer the use case from the brief and screen purpose. Ask only when ambiguity would change the component. Use component properties and approved variants, not a manual corner radius.

1. CA.com: Buttons/CA/Text Full-Rounded.
2. Otherwise, operational or business screens: Buttons/Text Semi-Rounded.
3. Other screens: Buttons/Text Full-Rounded.
4. iSC: the approved Fuchsia configuration, using the documented variant, mode, or semantic tokens and state mapping. Do not guess a shade or apply one flat colour to every state.

If CA.com and iSC requirements conflict, clarify rather than dropping either one.

## Layout

### Grid

Follow the Grid Layout Instruction Pack: breakpoints, column counts, column spans, margins, gutters, and container widths. Do not draw grid lines or grid-colour rectangles as part of the UI.

Keep layout-grid overlays hidden. Show them only when the user asks for a grid view. On frames you created or edited, hide the overlay without deleting the grid, changing its measurements, changing alignment to hide it, or removing its token bindings. Do not change unrelated frames or global viewing preferences.

### Flexible containers

Build screens with Auto Layout. Use Fill container for width, Hug contents for height, and documented maximum widths for readable content. Let text wrap and its height grow. Avoid fixed text heights that clip; truncate only when the user asks or the component guidelines require it.

Reflow multi-column sections into wrapped rows or vertical stacks at the documented breakpoints. Check those widths for overflow, clipping, collisions, and complete content. Do not claim automatic breakpoint switching when only separate breakpoint designs exist.

Keep library instances and their responsive variants. Do not detach them or edit instance sub-layer geometry to force responsiveness. Use fixed dimensions only for icons, approved controls, and intentionally constrained media, at their documented size and aspect ratio.

## B2C discovery

For B2C onboarding, browsing, and discovery, make the experience warm, welcoming, and benefit-led. Use friendly, concise language, expressive headings, clear descriptions, and recognisable action labels. Feature the most useful entry, group related options, and vary emphasis with approved patterns.

Use imagery, approved feature illustrations, and documented library gradients to support discovery. Match playfulness to the context. Keep wayfinding, boarding, safety, payments, errors, eligibility, prices, and terms direct, calm, accurate, and easy to find. Do not make the screen childish, cluttered, or gamified, and do not add forced humour, emojis, invented offers, or unnecessary interactions.

This direction does not authorise a new design-system standard or an unapproved asset. Instruction Packs, accessibility, icons, buttons, and tokens still apply.

## Finish check

- The packs for this task were read in full.
- If no Mobbin MCP is connected, the Mobbin reference is skipped. Otherwise it was reviewed for each new or recomposed screen, flow, or section, or the skip or failure reason is stated. References that were used are linked.
- Each control follows the component-choice rules. Selection uses an input selector.
- The same job uses the same component, variant, and configuration on every screen in the project.
- Every new local component is listed for the designers with its name, screen, job, and why no published component or closest established pattern fit.
- Icons, buttons, tokens, typography, spacing, colour, grid, and accessibility follow their sections. Grid overlays on frames you edited are hidden.
- No one-off pattern was added where a published pattern exists.
- Do not claim a pack was read, compliance was checked, or runtime behaviour was tested unless that happened.
- Creating or editing: correct violations in the requested scope. Review only: report them and do not edit the file.
