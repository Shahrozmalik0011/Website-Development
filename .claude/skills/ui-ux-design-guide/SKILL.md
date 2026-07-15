---
name: ui-ux-design-guide
description: Reference guide for choosing UI visual styles, color palettes, typography pairings, and industry-specific design conventions. Use when picking a design direction for a product, building a design system, or reviewing a UI for consistency and accessibility.
---

# UI/UX Design Guide

A reference for making concrete, defensible design decisions instead of defaulting to generic patterns. Use this alongside `frontend-design` for aesthetic direction and `design-taste-frontend` for anti-slop review — this skill focuses on picking the right style/palette/type system for the product's industry and function, and on UX conventions once that direction is set.

## Choosing a UI style

Match the style to the product's function and audience, not to what looks trendy. Common style families and where they fit:

- **Minimalism** — content-heavy products, editorial, docs. Risk: bland if typography/spacing isn't precise.
- **Neumorphism** — soft, tactile controls (settings panels, physical-device companion apps). Risk: poor contrast/accessibility if overused.
- **Glassmorphism** — layered overlays, OS-style panels, media-forward products. Risk: readability over busy backgrounds.
- **Brutalism** — portfolios, indie/creative brands wanting to signal boldness. Risk: hostile to unfamiliar users if used for transactional flows.
- **Claymorphism** — playful consumer apps, onboarding, kids/education products.
- **AI-native / conversational UI** — chat-first products, copilots, agents. Favor generous whitespace, streaming text affordances, clear turn-taking.
- **Hero-centric landing pages** — single product launches, one clear CTA.
- **Conversion-optimized landing pages** — paid acquisition funnels; prioritize above-the-fold clarity, social proof, single CTA repeated.
- **Feature-rich landing pages** — platforms/suites with multiple audiences; use tabs or scroll-sections per persona rather than one long feed.
- **Dashboard/BI styles** — dense data products. Prioritize scan-ability: consistent chart types, fixed color-to-metric mapping, minimal chrome around data.

Pick one primary style and apply it consistently; mixing more than one within a single product reads as unplanned rather than eclectic.

## Color systems

Anchor a palette in the product's category before picking hexes:

- **Finance / fintech** — deep blues, greens for growth, restrained accent color for CTAs; avoid saturated red except for loss/error states.
- **Healthcare** — calming blues/teals, high contrast for accessibility (many users are older or have low vision), avoid clinical all-white with no warmth.
- **E-commerce** — neutral background so product photography reads accurately; one strong accent color reserved for price/CTA.
- **Developer tools / SaaS** — dark-mode-first, syntax-highlight-compatible accents, avoid pure black backgrounds (use near-black, e.g. #0A0A0B) for reduced eye strain.
- **Creative / portfolio** — palette can be the signature; break the "6 neutral + 1 accent" rule deliberately if the brief calls for boldness.
- **Web3 / spatial computing** — dark backgrounds with glow/gradient accents are expected conventions, but avoid making every button a gradient — reserve gradients for primary actions only.

As a general system: pick 4–6 named hex values (background, surface, text-primary, text-secondary, one or two accents), derive hover/active/disabled states from those rather than inventing new colors, and check contrast ratios (WCAG AA: 4.5:1 for body text, 3:1 for large text/UI components).

## Typography pairing

Pair a display face with a body face that don't share the same personality by default:

- Characterful serif display + neutral grotesk body (editorial, premium brands)
- Grotesk display + humanist sans body (SaaS, dashboards)
- Monospace accents for data/code-adjacent products, never as body text at length
- Avoid pairing two display-weight faces against each other; one should recede

Use a deliberate type scale (e.g. a 1.25–1.5 ratio between steps) rather than arbitrary pixel values, and set line-height tighter for display sizes, looser for body copy.

## Industry-specific reasoning

When a brief names an industry, let it drive pattern selection, not just color:

- **SaaS/tech** — onboarding checklist patterns, empty states that teach, in-app upsells kept subtle
- **Finance** — show numbers precisely (no ambiguous rounding), confirmation steps before irreversible actions, audit-trail visibility
- **Healthcare** — plain-language copy, large touch targets, avoid dark patterns entirely (regulatory risk)
- **E-commerce** — persistent cart visibility, clear shipping/return info near CTA, urgency patterns used honestly (real stock counts, not fake countdowns)
- **Services/agencies** — case-study-driven layout, testimonials near CTA, contact-first navigation
- **Creative fields** — portfolio-first navigation, minimal chrome, let work fill the viewport

## Dashboards and data visualization

- Pick one chart type per metric shape and reuse it everywhere that metric appears (don't alternate bar/line for the same data across screens)
- Keep a fixed color-to-series mapping across all charts in the product
- Default to horizontal bar for ranked categorical comparisons, line for trends over time, avoid pie charts beyond 3–4 segments
- See the `dataviz` skill for detailed chart-construction and palette-validation guidance

## Tech stack notes

Match implementation approach to the stack in use (React, Vue, Svelte, Flutter, SwiftUI, etc.) — use the platform's native animation/layout primitives rather than porting patterns wholesale from a different ecosystem. For React/Next.js specifically, see `vercel-react-best-practices`; for React Native/Expo, see `vercel-react-native-skills`.

## UX conventions and accessibility

- Visible keyboard focus states on every interactive element, never `outline: none` without a replacement
- Respect `prefers-reduced-motion`
- Touch targets at least 44×44px on mobile
- Form errors appear next to the field they describe, in plain language, stating how to fix them
- Loading states: skeleton screens for content, spinners only for short indeterminate waits
- Empty states explain what would appear and offer the action to create the first item

## Anti-patterns to avoid

- Fake urgency (countdown timers that reset, "X people viewing this" with no real data)
- Dark patterns: pre-checked opt-ins, confirm-shaming ("No thanks, I don't want to save money"), hidden cancellation flows
- Decorative animation that delays task completion
- Numbered step markers on content that isn't actually sequential
- Copying a competitor's layout wholesale instead of designing for this product's actual content

## Pre-delivery checklist

- [ ] Palette has a named token for every color in use — no ad hoc hex values
- [ ] Type scale is consistent across the page/product
- [ ] Contrast checked for text and interactive elements (WCAG AA minimum)
- [ ] Responsive down to mobile width
- [ ] Keyboard navigable, focus visible
- [ ] Reduced motion respected
- [ ] Copy reviewed for plain language and active voice
- [ ] No anti-patterns from the list above present
