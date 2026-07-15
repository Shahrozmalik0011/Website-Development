# Industry-Specific Guidance and Anti-Patterns

## Pattern selection by industry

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
- Default to horizontal bar for ranked categorical comparisons, line for trends over time, avoid pie charts beyond 3-4 segments
- See the `dataviz` skill for detailed chart-construction and palette-validation guidance

## Tech stack notes

Match implementation approach to the stack in use (React, Vue, Svelte, Flutter, SwiftUI, etc.) — use the platform's native animation/layout primitives rather than porting patterns wholesale from a different ecosystem. For React/Next.js specifically, see `vercel-react-best-practices`; for React Native/Expo, see `vercel-react-native-skills`.

## Anti-patterns to avoid

- Fake urgency (countdown timers that reset, "X people viewing this" with no real data)
- Dark patterns: pre-checked opt-ins, confirm-shaming ("No thanks, I don't want to save money"), hidden cancellation flows
- Decorative animation that delays task completion
- Numbered step markers on content that isn't actually sequential
- Copying a competitor's layout wholesale instead of designing for this product's actual content
