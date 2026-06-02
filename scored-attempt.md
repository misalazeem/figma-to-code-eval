# A scored sample attempt

A made-up but realistic candidate submission for the same spec, scored against the rubric. Use it as the calibration example for the rest of the grading set.

## Candidate's submission, in summary

The candidate produced a single HTML file that:

- Used a three-column grid that does not stack on mobile (overflow at small widths).
- Wired the billing toggle, but the "Annual" prices are hard-coded only on the Pro card. Starter and Team keep their monthly prices when the user toggles.
- Used a flat purple background instead of the radial gradient.
- Used square checkmarks on the feature list instead of filled circles.
- Forgot the "Save 17%" pill on the Annual button.
- Used `<div>` instead of `<button>` for the toggle and the CTAs, which breaks keyboard access.

## Scoring

| Axis | Score | Note |
|---|---|---|
| Visual fidelity | 2 | Layout is recognisable. Colours are off. Background, feature ticks, and the missing pill are visible misses. |
| Runtime correctness | 2 | Toggle is wired but updates only one of three cards. Mobile breakpoint broken. Toggle not keyboard accessible because it isn't a `<button>`. |

**Total: 4 / 10**

## What I'd send back

A short note to the candidate, in this order:

1. Toggle should update all three prices. Right now it updates only the middle card. This is the single highest-impact fix.
2. The toggle and the CTAs need to be real `<button>` elements. The current `<div>` versions aren't reachable by keyboard.
3. Add the mobile media query so cards stack below 880 px.
4. The visual misses (gradient background, filled-circle ticks, save pill) are smaller individually but together drag the fidelity score below acceptable.

Total time to grade: about 9 minutes. That's the budget I aim for; anything past 15 means the rubric is the wrong shape for the submission and I should rewrite the rubric, not push the rater.
