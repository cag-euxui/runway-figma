---
name: create-runway-icon
description: Draft new Runway system icons for Ansel Wei’s library review.
---

# Create a Runway icon

1. Read the current [Iconography Instruction Pack](https://www.figma.com/design/KGfkA7Yu0yBOdLTCa5fQwZ?node-id=5761-2505). Identify the concept and use case. Skip archived, playground, and “do not use” content.
2. When invoked to create an icon, treat the request as library-maintainer draft work. Design a new glyph; do not search for an approved icon or substitute an existing instance. Search or place an existing linked icon only when explicitly asked to find or reuse one. Never redraw, detach, rotate, flip, or change the stroke of a linked icon. System icons are for actions, objects, navigation, and status; feature icons are for quick links, cards, and supporting illustrations, not controls. Brand marks are not substitutes.
3. Keep every new icon separate from published assets on the “Draft for library review” board. Name Ansel Wei as reviewer. Do not publish, mark the draft approved, or claim review was requested unless it was actually sent. For new icon components for Ansel's review, do not write a component description that says review is required.
4. Use the [Alarm component set](https://www.figma.com/design/KGfkA7Yu0yBOdLTCa5fQwZ?node-id=932-701) as a reference for structure and optical weight, not as artwork to copy. Draw the simplest recognizable glyph on a 24 × 24 px grid with a 2 px margin. Use a 2 px stroke with round terminals for Outline. Match the family’s optical size and keep an editable stroke master.
5. Name one component set per concept, with a `Style` property for Outline, Duotone, and Solid. Use `Icon/Primary` with `Icons/colour-icon-primary`; Duotone adds `Icon/Secondary` with `Icons/colour-icon-secondary`. Default to grey; use only approved colour tokens. Redesign an unclear Outline or Solid, or mark it NA. Treat the current pack as authoritative if older template notes differ.
6. Compare the draft with its peers at 12, 16, 20, 24, 32, and 40 px. Choose Solid or Outline for readability in context; Outline is recommended above 32 px, and Duotone is for a standalone message. Label ambiguous glyphs, hide decorative ones from assistive technology, and keep control hit areas at the platform minimum.
7. For Storybook or font export, work on a copy: outline strokes, flatten the export artwork to one path, and set artwork constraints to Scale. Keep the editable master and token-bound component variants intact. Prepare new icons for Ansel Wei’s review; do not publish or call a draft approved.

## Aeroplane icons

If the icon is aeroplane-related — airplane, aircraft, plane, flight, arrival, departure, or another aircraft glyph — follow these published sets for the aircraft silhouette, angle, optical weight, and how a badge sits on the plane. Open both before drawing. Match that construction. Do not invent a different plane drawing.

[Plane component set](https://www.figma.com/design/KGfkA7Yu0yBOdLTCa5fQwZ/%F0%9F%91%BB-Iconography?node-id=29-1393&t=tHhavEKe9XtVgKZm-4)
[Saved Added Flight component set](https://www.figma.com/design/KGfkA7Yu0yBOdLTCa5fQwZ/%F0%9F%91%BB-Iconography?node-id=29-1444&t=tHhavEKe9XtVgKZm-4)

Use them as the aircraft reference the way the Alarm set is used for general structure. The new glyph is still a separate draft on “Draft for library review.” Do not redraw, detach, rotate, flip, or change the stroke of these linked icons.

## Transportation icons

If the icon is transportation-related and is not an aeroplane glyph — car, vehicle, taxi, bus, train, shuttle, or similar ground transport — follow this published set for the vehicle silhouette, proportions, and optical weight. Open it before drawing. Match that construction. Do not invent a different vehicle drawing.

[Private Hire Vehicle Car component set](https://www.figma.com/design/KGfkA7Yu0yBOdLTCa5fQwZ/%F0%9F%91%BB-Iconography?node-id=666-2372&t=tHhavEKe9XtVgKZm-4)

Use it as the transport reference the way the Alarm set is used for general structure. Aeroplane-related icons still follow the aeroplane sets above. The new glyph is still a separate draft on “Draft for library review.” Do not redraw, detach, rotate, flip, or change the stroke of this linked icon.

## Review layout for any new icon
Use a reusable board named “Draft for library review.” Keep the icon concept as a title inside the board, not in the board name. Place the labeled, editable 24 × 24 px stroke master beside the component set and align it with the variants. Check that the artwork fits inside the master without clipping.

## Size checks
Still check readability at 12, 16, 20, 24, 32, and 40 px. Do not leave a size-proof grid or peer previews on the board unless explicitly requested.
