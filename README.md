# Component Contract — RecommendationCarousel

## Purpose
A horizontally scrolling list of recommended titles. Supports keyboard-only and screen reader users with predictable navigation and persistent focus.

## Semantic Guarantees
- Rendered as a named region using a heading association:
  - `section aria-labelledby="<heading-id>"`
  - Heading provides the accessible name (e.g., "Recommended for you")
- Items are expressed as a semantic list:
  - `ul` containing `li` items

## Interaction Guarantees (Keyboard)
### Focus Entry / Exit
- `Tab` enters the carousel on the **active item** (roving tabindex: one item `tabindex="0"`, all others `-1`).
- `Shift+Tab` exits to the previous focusable element without trapping.

### Within-carousel Navigation (roving tabindex)
- `ArrowRight`: move active item +1 (clamped)
- `ArrowLeft`: move active item -1 (clamped)
- `Home`: move to first item
- `End`: move to last item
- `Enter`: activates the focused item (link navigation)

### Optional Paging (Not implemented by default)
- `PageDown/PageUp` may be added later for page jumps.

## Controls
- Prev/Next buttons are separate tab stops.
- Controls have accessible names:
  - Prev: `aria-label="Previous recommendations"`
  - Next: `aria-label="Next recommendations"`

## Screen Reader Parity
- A polite live region announces active position changes (throttled):
  - “Item X of Y: <Title>”
- Live region updates on **keyboard-driven** active changes.

## Focus Persistence Rules
- The active (focused) item must remain mounted while focused.
- Scrolling/translation must not move DOM focus.
- On active change, ensure the item is scrolled into view without obscuring focus.

## Visual Requirements
- Visible focus indicator using design tokens (3:1 contrast minimum against adjacent colors).
- Selected/active style distinct from hover.
- Motion respects `prefers-reduced-motion`.

## ARIA Policy (Minimal)
- Do not use `role="application"`.
- Do not use `aria-roledescription="carousel"` by default.
- Use ARIA only for:
  - Control labels (`aria-label`)
  - Region naming (`aria-labelledby`)
  - Live region (`aria-live="polite"`)

## Forbidden
- Focus trap behavior
- Multiple tabbable elements per item by default (unless explicitly designed + documented)
- Auto-advance/autoplay without a user-controlled pause mechanism (would impact WCAG 2.2.2)
