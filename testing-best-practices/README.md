# Testing Best Practices

A structured repository for creating and maintaining Testing Best Practices for React applications optimized for agents and LLMs.

## Structure

- `rules/` - Individual rule files (one per rule)
  - `_sections.md` - Section metadata (titles, impacts, descriptions)
  - `_template.md` - Template for creating new rules
  - `testing-*.md` - Individual rule files
- `metadata.json` - Document metadata (version, organization, abstract)

## Getting Started

### Creating a New Rule

1. Copy `rules/_template.md` to `rules/testing-description.md`
2. Fill in the frontmatter (title, impact, tags)
3. Write clear examples with "Incorrect" and "Correct" sections
4. Add references to official documentation

### Rule Format

Each rule follows this structure:

```markdown
---
title: Rule Title Here
impact: HIGH
impactDescription: Brief impact description
tags: tag1, tag2, tag3
---

## Rule Title Here

Brief explanation of why this rule matters.

**Incorrect (what to avoid):**

\`\`\`tsx
// Bad example
\`\`\`

**Correct (best practice):**

\`\`\`tsx
// Good example
\`\`\`

Reference: [Link](https://example.com)
```

## Impact Levels

- **CRITICAL**: Must-follow rules for correctness and reliability
- **HIGH**: Significant impact on test quality and maintainability
- **MEDIUM**: Moderate improvements in test clarity and robustness
- **LOW**: Minor optimizations and polish

## Available Rules

### Unit Testing
- `testing-dom-first.md` - Test DOM rendering before logic

## Contributing

When adding new rules:
1. Use clear, concrete examples
2. Explain the "why" behind each rule
3. Keep rules focused on a single concept
4. Include references to official documentation
