# Color Systems and Typography Reference

## Color by industry

Anchor a palette in the product's category before picking hexes:

- **Finance / fintech** — deep blues, greens for growth, restrained accent color for CTAs; avoid saturated red except for loss/error states.
- **Healthcare** — calming blues/teals, high contrast for accessibility (many users are older or have low vision), avoid clinical all-white with no warmth.
- **E-commerce** — neutral background so product photography reads accurately; one strong accent color reserved for price/CTA.
- **Developer tools / SaaS** — dark-mode-first, syntax-highlight-compatible accents, avoid pure black backgrounds (use near-black, e.g. `#0A0A0B`) for reduced eye strain.
- **Creative / portfolio** — palette can be the signature; break the "6 neutral + 1 accent" rule deliberately if the brief calls for boldness.
- **Web3 / spatial computing** — dark backgrounds with glow/gradient accents are expected conventions, but avoid making every button a gradient — reserve gradients for primary actions only.

## Building a palette

Pick 4–6 named hex values (background, surface, text-primary, text-secondary, one or two accents), derive hover/active/disabled states from those rather than inventing new colors, and check contrast ratios (WCAG AA: 4.5:1 for body text, 3:1 for large text/UI components).

## Typography pairing

Pair a display face with a body face that don't share the same personality by default:

- Characterful serif display + neutral grotesk body (editorial, premium brands)
- Grotesk display + humanist sans body (SaaS, dashboards)
- Monospace accents for data/code-adjacent products, never as body text at length
- Avoid pairing two display-weight faces against each other; one should recede

Use a deliberate type scale (e.g. a 1.25–1.5 ratio between steps) rather than arbitrary pixel values, and set line-height tighter for display sizes, looser for body copy.
