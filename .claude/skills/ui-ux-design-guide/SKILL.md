---
name: ui-ux-design-guide
description: Reference guide for choosing UI visual styles, color palettes, typography pairings, and industry-specific design conventions. Use when picking a design direction for a product, building a design system, or reviewing a UI for consistency and accessibility.
---

# UI/UX Design Guide

A reference for making concrete, defensible design decisions instead of defaulting to generic patterns. Use alongside `frontend-design` for aesthetic direction and `design-taste-frontend` for anti-slop review — this skill focuses on picking the right style, palette, and type system for the product's industry and function, and on UX conventions once that direction is set.

## When to Use

- Choosing a visual style direction for a new product or page
- Picking a color palette or typography pairing for a specific industry
- Reviewing an existing UI for accessibility and consistency gaps
- Deciding chart/dashboard conventions for a data-heavy product

## When Not to Use

- Pure implementation questions with no design decision involved (see the relevant framework skill instead, e.g. `vercel-react-best-practices`)
- Deep animation/motion work (see `motion-framer` or `gsap-master`)
- General aesthetic risk-taking and copywriting (see `frontend-design`)

## Workflow

1. Identify the product's industry/category and primary function (transactional, informational, dashboard, portfolio, etc.).
2. Read `references/ui-styles.md` and pick one primary style — don't mix more than one per product.
3. Read `references/color-and-typography.md` to anchor the palette and type pairing in that industry.
4. Read `references/industry-guidance.md` for pattern conventions and anti-patterns specific to the category.
5. Before delivery, run through `references/accessibility-checklist.md`.

## Reference Files

- `references/ui-styles.md` — style families, where each fits, and its main risk
- `references/color-and-typography.md` — palette-by-industry guidance and type pairing rules
- `references/industry-guidance.md` — pattern selection by industry, dashboard/chart conventions, anti-patterns
- `references/accessibility-checklist.md` — UX/accessibility conventions and a pre-delivery checklist
