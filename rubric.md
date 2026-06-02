# Grading rubric

Two axes, each scored 1 to 5. A perfect submission is 10.

## Axis 1: visual fidelity

How close does the rendered output look to the reference design?

| Score | What this looks like |
|---|---|
| 5 | Pixel-tight at the standard breakpoint. Spacing, type weights, colour values, gradient angle, and shadow softness all match. |
| 4 | Off in one small detail (e.g. a slightly different corner radius, a different shade in the muted text). |
| 3 | Layout matches, but multiple small visual details drift (spacing, type scale, gradient direction). |
| 2 | Layout is recognisable but feels different. Colours close to right family, but proportions off. |
| 1 | The render does not read as the same component as the reference. |

Things to check at the standard breakpoint:
- Card heights match across the three tiers (CTAs aligned at the bottom).
- The middle card is visually lifted, not just colored.
- Feature-list ticks render as filled circles, not bare checkmarks.
- The toggle pill has a clearly active state.

## Axis 2: runtime correctness

Does the page behave the way the spec says it should?

| Score | What this looks like |
|---|---|
| 5 | Every interaction works. Toggle updates all three prices. Stacking on mobile works. Buttons keyboard-focusable. No console errors. |
| 4 | Toggle works and renders correctly, but one minor interaction is off (e.g. the toggle's `aria-selected` state is not updated). |
| 3 | Toggle works but the annual price values are wrong on at least one tier, or the layout breaks at the mobile breakpoint in a way that's still legible. |
| 2 | Toggle is wired but only updates one card, or breaks the layout when clicked. |
| 1 | Toggle does not work at all, or the page throws a console error on load. |

Things to check:
- Click "Annual": all three prices change.
- Click "Monthly" again: all three prices revert.
- Resize to ~600 px wide: cards stack with no horizontal scroll.
- Tab through the buttons: focus is visible.
- Open devtools console: no errors or warnings caused by the page.

## Total

`fidelity + correctness = total`. Use it as a raw signal, not a passing threshold; for most contracts I'd accept 8/10 and flag anything below 6 for rework.
