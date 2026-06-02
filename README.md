# Sample 5: Figma-to-code golden solution

A self-contained UI component built to a written design spec, plus a grading rubric and one scored sample attempt. This is the shape I use when the contract is "translate this Figma frame into a single-file HTML reference, then grade the candidate submissions that come back."

## What's in here

```
05-figma-to-code-golden/
├── README.md            # this file
├── design-spec.md       # the written brief (stands in for a Figma link)
├── golden.html          # my reference build, single file, no build step
├── rubric.md            # how I score a candidate's submission
└── scored-attempt.md    # a realistic candidate attempt, graded against the rubric
```

## How to view the golden

Open `golden.html` in any modern browser. Double-click the file or:

```bash
xdg-open golden.html        # Linux
open golden.html            # macOS
start golden.html           # Windows
```

Everything is inline. No npm install. No CDN. No fonts other than the system stack.

## "Where do I get a Figma file to grade against?"

For this sample I wrote the design as a markdown spec instead of pointing at a Figma frame. The reason: a public spec is portable, and you can open it in any browser without a Figma account. In a real contract the spec would be replaced by a Figma frame link plus the same written notes.

If you want to swap in your own Figma source for practice, here is the cheapest way to find one:

1. Sign in to figma.com.
2. Go to the **Community** tab (or browse `figma.com/community`).
3. Filter by **Free**, then by **UI Kit** or **Components**.
4. Pick a single screen with one clear component on it (a pricing card, a stats widget, a sign-up form, a settings panel). Avoid full templates with twenty screens; they are too large to grade.
5. Click **Open in Figma** to copy it into your drafts.
6. Right-click the frame in your drafts, choose **Copy link to selection**. That is the URL you would attach to a brief.

Communities I have used as the source design for real grading work:

- `figma.com/community/file/...` filtered by "Pricing card" or "SaaS pricing".
- `figma.com/community/file/...` filtered by "Mobile login screen" (small surface area, easy to grade in 10 minutes).
- The default Figma "Untitled UI" community kit, which has many small components broken out individually.

A good rule of thumb: if a single frame fits on one laptop screen at 1x and has fewer than ten distinct interactive elements, it's the right size for a graded task. Anything bigger and the rubric stops fitting on one page.

## What this folder shows

If you hire me to build a Figma-to-code grading pipeline, you would get:

1. A single-file reference build per design, no build step, that works offline.
2. A two-axis rubric (fidelity, correctness) with anchors at each score level, not just numbers.
3. One scored example attempt per brief, used to calibrate the pod of raters before the real batch starts.
4. A short reply note per candidate submission, written in plain language, that points at the highest-impact fix first.

The reason for the example attempt is the same reason I keep one in the trajectory-evaluation folder: a rubric without a worked example produces noisy scores, and noisy scores degrade the reward signal fast.
