# UX Conventions, Accessibility, and Pre-Delivery Checklist

## UX conventions and accessibility

- Visible keyboard focus states on every interactive element, never `outline: none` without a replacement
- Respect `prefers-reduced-motion`
- Touch targets at least 44x44px on mobile
- Form errors appear next to the field they describe, in plain language, stating how to fix them
- Loading states: skeleton screens for content, spinners only for short indeterminate waits
- Empty states explain what would appear and offer the action to create the first item

## Pre-delivery checklist

- [ ] Palette has a named token for every color in use — no ad hoc hex values
- [ ] Type scale is consistent across the page/product
- [ ] Contrast checked for text and interactive elements (WCAG AA minimum)
- [ ] Responsive down to mobile width
- [ ] Keyboard navigable, focus visible
- [ ] Reduced motion respected
- [ ] Copy reviewed for plain language and active voice
- [ ] No anti-patterns present (see `industry-guidance.md`)
