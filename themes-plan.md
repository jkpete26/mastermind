# Mastermind Theme Expansion Plan

## Goal

Add several color palettes that players can use in either Light or Dark mode. Keep palette choice separate from display mode so either setting can change without changing the other.

## Proposed palettes

- **Classic** — the current familiar colors and neutral surfaces.
- **Ocean** — cool blue and teal accents and surfaces.
- **Forest** — green accents and natural, muted surfaces.
- **Sunset** — warm coral and amber accents and surfaces.
- **Christmas** — evergreen and cranberry accents with warm gold details.
- **Thanksgiving** — harvest orange, rust, and golden-brown accents.
- **Winter** — icy blues and silvers with a deep navy contrast.
- **Halloween** — vivid orange and purple accents with charcoal surfaces.

## Seasonal effects

- **Winter and Christmas:** show gently falling snowflakes across the webpage background.
- **Thanksgiving:** show gently falling leaves along both sides of the webpage.
- **Halloween:** show continuously falling jack-o'-lanterns across the webpage.
- Keep the effects behind or outside the game controls and board so they do not block play, clicks, or reading.
- Respect reduced-motion preferences by disabling falling movement when the player has requested reduced motion.

## Appearance requirements

- Every palette must have both a Light and a Dark version.
- In Light mode, all six selectable game pegs must use the same white center symbol color.
- Keep the white symbols visible against bright peg colors with a subtle dark outline or shadow.
- In Dark mode, use one consistent center symbol color across all six pegs, chosen for visibility against the peg colors.
- Maintain readable text, visible controls and focus indicators, and clear feedback pegs in all palette and mode combinations.
- Keep each peg's shape and color identity distinct; changing a theme must not change gameplay.

## Player controls

- On a first visit, let the player choose a palette and Light or Dark mode before starting.
- In the game header, provide a palette selector and a separate Light/Dark control.
- Apply changes immediately and remember both settings for the next visit.

## Implementation plan

1. [x] **Separate palette and mode state.** Define accepted palette and mode values in JavaScript and track both separately in game state. The current `data-theme` remains the Light/Dark compatibility hook until the CSS step.
2. [x] **Add the selection controls.** Add accessible palette and mode controls for Classic, Ocean, Forest, Sunset, Christmas, Winter, Thanksgiving, and Halloween to the welcome screen and header; selections apply independently.
3. [x] **Define seasonal CSS combinations.** Add Light and Dark colors for Ocean, Forest, Sunset, Christmas, Winter, Thanksgiving, and Halloween, with falling snowflakes for Christmas and Winter, falling leaves for Thanksgiving, and falling jack-o'-lanterns for Halloween, keeping peg center symbols consistent within each mode.
4. [x] **Save and restore preferences.** Store palette and mode separately, and apply them before first paint to avoid a flash of the wrong appearance.
5. [x] **Preserve existing preferences.** Map an existing `mastermind.theme.v1` value of `light` or `dark` to the Classic palette and that display mode.
6. [x] **Review implemented combinations.** Reviewed all eight palettes in both modes for peg symbol contrast, text, controls, feedback markers, focus outlines, palette-scoped seasonal effects, reduced-motion behavior, and responsive rules. The 33 existing tests pass. A browser-based visual review was unavailable in this environment.

## Files involved when implementation is authorized

- `index.html` — early preference restoration, welcome controls, and header controls
- `script.js` — palette and mode state, selection, migration, and persistence
- `style.css` — palette colors, Light/Dark surfaces, and consistent peg symbol colors

## Working agreement

Until implementation is explicitly authorized, edit only this plan file. When code work is authorized, explain each code change line by line in plain English before making it.
