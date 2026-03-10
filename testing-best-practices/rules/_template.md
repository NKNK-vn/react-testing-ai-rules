---
title: Rule Title Here
impact: MEDIUM
impactDescription: Optional description of impact (e.g., "Catches 80% of UI bugs")
tags: testing, tag2, tag3
---

## Rule Title Here

**Impact: MEDIUM (optional impact description)**

Brief explanation of the rule and why it matters. This should be clear and concise, explaining the testing implications.

**Incorrect (what to avoid):**

```tsx
// Bad test example here
it('should do something', () => {
  const result = badApproach()
  expect(result).toBe(true)
})
```

**Correct (best practice):**

```tsx
// Good test example here
it('should do something correctly', () => {
  render(<Component />)
  expect(screen.getByRole('button')).toBeInTheDocument()
})
```

Reference: [Link to documentation or resource](https://testing-library.com/docs/)
