---
name: runway-figma-agent
description: Use the components, variables, styles, and tokens selected in Figma Agent Libraries to create or modify Changi Airport Group interfaces in accordance with the Runway Design Language System (DLS).
---

---

name: follow-design-guidelines
description: Apply our product design guidelines whenever creating, modifying, reviewing, or critiquing UI.
-----------------------------------------------------------------------------------------------------------

# Design System Guidelines

Whenever you create, modify, review, or critique UI, you MUST follow our design system guidelines.

## Source of truth

Our design guidelines are maintained here:

[https://github.com/cag-euxui/runway-foundations/blob/2537c4d1f41c681093b70a64987022cac61fc0b4/SKILL.md]

[https://github.com/cag-euxui/runway-foundations/blob/2537c4d1f41c681093b70a64987022cac61fc0b4/runway-dls-extended-palette.md]

[https://github.com/cag-euxui/runway-foundations/blob/2537c4d1f41c681093b70a64987022cac61fc0b4/runway-dls-usage-guide.md]

[https://github.com/cag-euxui/runway-md-components/blob/62b11d0b95cea1dab5d276668fa997f0f5ff3c5f/README.md]

Before beginning design work:

1. Read the design guidelines from the source above.
2. Treat those guidelines as the source of truth for design decisions.
3. If the guidelines conflict with assumptions or generic design best practices, follow our guidelines.
4. If you cannot access or read the guidelines, tell me before proceeding rather than guessing.

## Figma design system

When a Figma library is connected:

1. Inspect available components, component properties, variables, styles, and patterns before creating new elements.
2. Prefer existing design-system components over creating new components or drawing equivalent UI manually.
3. Use existing variables and styles for color, typography, spacing, radius, effects, and other tokens whenever available.
4. Respect component properties and variants rather than detaching or manually overriding components.
5. Do not introduce new visual patterns when an equivalent pattern already exists in the design system.

## Applying the guidelines

For every UI task:

1. Understand the requested user flow and purpose.
2. Review the relevant design guidelines.
3. Identify relevant existing Figma components and variables.
4. Build using those components and variables.
5. Apply the documented layout, spacing, typography, color, interaction, content, and accessibility rules.
6. Check the completed design against the guidelines before finishing.

## Design-system gaps

If the requested design requires something that is not covered by the guidelines or existing components:

* Do not silently invent a new design-system rule.
* Use the closest established pattern where reasonable.
* Clearly identify the gap.
* Explain any new pattern or component you introduced.

## Final review

Before completing a task, verify:

* Existing components were reused where appropriate.
* Design-system variables and styles were used where available.
* Layout and spacing follow the guidelines.
* Typography follows the guidelines.
* Colors follow the guidelines.
* Component variants and states are correct.
* Interaction patterns follow the guidelines.
* Accessibility requirements are satisfied.
* No unnecessary one-off components or styles were introduced.

If you find violations, correct them before finishing.
