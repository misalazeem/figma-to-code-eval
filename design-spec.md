# Design spec

A short description of what the candidate is asked to build. In a real grading workflow this would point at a specific Figma frame; for this sample I include a written spec so anyone reading the folder can grade a submission without opening Figma.

## Component

A single-page pricing section, three tiers (Starter, Pro, Team), with a monthly-vs-annual billing toggle that updates the displayed prices in place.

## Layout

- Centered hero at the top with a title, one-line subtitle, and the billing toggle.
- Three cards in a row, equal height, 24 px gap.
- The middle card is the "Most popular" tier, visually lifted and using the brand gradient as a background.
- On screens narrower than ~880 px, cards stack vertically.
- Page background is dark with soft radial brand-color glows in the top corners.

## Tier content

### Starter
- Monthly: $9 / month, annual equivalent: $7 / month
- Summary: "For a solo builder shipping the first version."
- Features: 1 project, 5 GB storage, Community support, Basic analytics
- CTA: "Start with Starter"

### Pro (featured)
- Monthly: $29 / month, annual equivalent: $24 / month
- Badge: "Most popular"
- Summary: "For small teams who need more room and faster help."
- Features: 10 projects, 100 GB storage, Priority email support, Advanced analytics, Custom domains
- CTA: "Upgrade to Pro"

### Team
- Monthly: $79 / month, annual equivalent: $66 / month
- Summary: "For growing teams who care about audit trails and SSO."
- Features: Unlimited projects, 1 TB storage, Priority live chat, Role-based access, SSO & audit log
- CTA: "Talk to sales"

## Interaction

Clicking the "Annual" pill in the billing toggle swaps every visible price to the annual figure. Clicking "Monthly" swaps them back. The toggle has a visible active state that follows the selected pill. The annual pill carries a small "Save 17%" chip.

## Tokens

- Background base: `#0b0f1a`
- Card surface: `#ffffff`
- Brand gradient: `#6366f1 → #a855f7`
- Body text on dark: `#f3f4f6`
- Muted text: `#6b7280`
- Card corner radius: 18 px
- Card shadow: dropped soft shadow, 30 px blur, downward offset

## Technical constraints

- Single file: HTML, CSS, and JS all in one `.html`.
- No build step, no framework, no NPM.
- CDN-only allowed for any external dependency. None used in the golden.
- Must work offline once loaded.
- Must keep semantic HTML (proper headings, button elements, ARIA on the toggle).
