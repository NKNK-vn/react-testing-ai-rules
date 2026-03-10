---
applyTo:
  - '**/*.test.{ts,tsx,js,jsx}'
  - '**/*.spec.{ts,tsx,js,jsx}'
  - '**/tests/**'
  - '**/__tests__/**'
description: Testing best practices for React unit tests with DOM-first approach
---

# Testing Best Practices Skill

This skill provides comprehensive testing guidelines for React applications, focusing on DOM-first testing and user-centric test design.

## When to Use This Skill

Apply this skill when:

- ✅ Writing new unit tests for React components
- ✅ Reviewing or refactoring existing tests
- ✅ Setting up test files for new features
- ✅ Debugging failing tests
- ✅ Adding test coverage to legacy code

## Core Rule: Test DOM First

**CRITICAL:** Always verify DOM rendering before testing logic, interactions, or implementation details.

### Quick Reference

```tsx
// 1. Test DOM Structure First
it('should render main elements', () => {
  render(<Component />);
  expect(screen.getByRole('button')).toBeInTheDocument();
});

// 2. Then Test Data Display
it('should display loaded data', async () => {
  mockApi.mockResolvedValue({ data: mockData });
  render(<Component />);
  expect(await screen.findByText('Item 1')).toBeInTheDocument();
});

// 3. Finally Test Interactions
it('should handle user click', async () => {
  render(<Component />);
  await userEvent.click(screen.getByRole('button'));
  expect(screen.getByText('Clicked')).toBeInTheDocument();
});
```

## Testing Priority Checklist

When writing tests, follow this order:

1. **DOM Structure** ✓
   - Does the component render?
   - Are all main elements present (table, form, buttons)?

2. **Visible Content** ✓
   - Are titles and labels correct?
   - Is text content displayed properly?

3. **Data Display** ✓
   - Does API data render correctly?
   - Are all data fields shown?

4. **User Interactions** ✓
   - Do buttons trigger correct actions?
   - Do forms submit properly?

5. **Edge Cases** ✓
   - Empty states, loading states, error states

6. **Implementation Details** ⚠️
   - Only test if absolutely necessary

## Common Patterns

### Mocking Complex Components (Using testid)

Keep mocks simple and maintainable using the `testid` pattern:

```tsx
describe('MyComponent', () => {
  // Mock child components with testid
  jest.mock('@/components/Modal', () => ({
    __esModule: true,
    default: () => <div data-testid="mock-modal" />,
  }));

  jest.mock('@/components/Form', () => ({
    __esModule: true,
    default: () => <div data-testid="mock-form" />,
  }));

  // Mock service
  jest.mock('@/services/api');

  beforeEach(() => {
    jest.clearAllMocks();
  });

  it('should render mocked components', () => {
    render(<MyComponent />);
    expect(screen.getByTestId('mock-modal')).toBeInTheDocument();
  });
});
```

**Why testid pattern?**
- ✅ Fast to write and understand
- ✅ Hard to accidentally break
- ✅ Forces integration tests for actual behavior
- ✅ Clear test intent

See [testing-mock-child-components.md](../rules/testing-mock-child-components.md) for detailed mocking strategies.

### Testing Async Data Loading

```tsx
it('should display data after loading', async () => {
  const mockData = [
    { id: 1, name: 'Item 1' },
    { id: 2, name: 'Item 2' },
  ];

  mockApi.mockResolvedValue({ data: mockData, success: true });

  render(<Component />);

  // Wait for async operation
  expect(await screen.findByText('Item 1')).toBeInTheDocument();
  expect(screen.getByText('Item 2')).toBeInTheDocument();
});
```

### Testing User Interactions

```tsx
it('should open modal on button click', async () => {
  render(<Component />);

  const button = screen.getByRole('button', { name: /open modal/i });
  await userEvent.click(button);

  expect(screen.getByRole('dialog')).toBeInTheDocument();
  expect(screen.getByText(/modal title/i)).toBeInTheDocument();
});

it('should submit form with input data', async () => {
  render(<FormComponent />);

  await userEvent.type(screen.getByLabelText(/name/i), 'John Doe');
  await userEvent.type(screen.getByLabelText(/email/i), 'john@example.com');
  await userEvent.click(screen.getByRole('button', { name: /submit/i }));

  expect(mockSubmit).toHaveBeenCalledWith({
    name: 'John Doe',
    email: 'john@example.com',
  });
});
```

## Query Selection Guide

Use queries in this priority order:

```tsx
// 1. BEST: Accessible queries (what users/screen readers interact with)
screen.getByRole('button', { name: /click me/i });
screen.getByLabelText(/username/i);
screen.getByPlaceholderText(/search/i);

// 2. GOOD: Semantic queries
screen.getByText(/submit/i);
screen.getByAltText(/company logo/i);
screen.getByTitle(/tooltip text/i);

// 3. LAST RESORT: Test IDs (only when nothing else works)
screen.getByTestId('custom-element');
```

## Avoid These Mistakes

❌ **Don't test implementation details**

```tsx
// Bad
expect(wrapper.state('count')).toBe(5);
expect(component.instance().method()).toBe(true);
```

✅ **Do test user-visible behavior**

```tsx
// Good
expect(screen.getByText('Count: 5')).toBeInTheDocument();
```

---

❌ **Don't use shallow rendering**

```tsx
// Bad
const wrapper = shallow(<Component />);
```

✅ **Do use full rendering**

```tsx
// Good
render(<Component />);
```

---

❌ **Don't forget to wait for async**

```tsx
// Bad
render(<Component />);
expect(screen.getByText('Loaded')).toBeInTheDocument(); // ❌ May fail
```

✅ **Do wait for async operations**

```tsx
// Good
render(<Component />);
expect(await screen.findByText('Loaded')).toBeInTheDocument();
```

## Related Rules

- [testing-dom-first.md](../rules/testing-dom-first.md) - DOM-first testing methodology
- [testing-mock-child-components.md](../rules/testing-mock-child-components.md) - Mocking strategies for complex components

## File Structure

Organize test files:

```
src/
  components/
    Button/
      index.tsx
      index.test.tsx          # Co-located with component
      Button.stories.tsx
  pages/
    Admin/
      Company/
        components/
          CompanyList/
            index.tsx
            index.test.tsx    # Co-located with page component
```

## Troubleshooting Common Errors

### Error: "Element type is invalid: expected a string... but got: undefined"

**Problem:** A child component is using a component that isn't properly mocked.

**Solution:**
1. Read the error message to identify which component has the issue
2. Open that component file and check its imports
3. Mock ALL missing dependencies in your test

**Example:**
```
Error: Check the render method of `CreateCompany`.
```

Find CreateCompany → Check imports → Mock missing ones:

```tsx
// CreateCompany uses FormattedMessage - add to mock!
jest.mock('@umijs/max', () => ({
  useIntl: () => ({ formatMessage: ({ id }) => id }),
  getIntl: () => ({ formatMessage: ({ id }) => id }),
  useDispatch: () => jest.fn(),
  FormattedMessage: ({ id, defaultMessage }) => <span>{defaultMessage || id}</span>, // ← Add this
}));

// CreateCompany uses AccessComp - mock it!
jest.mock('@/components/Access/AccessComp', () => ({
  __esModule: true,
  default: ({ children }) => <>{children}</>, // ← Add this
}));
```

See [testing-mock-child-components.md](./rules/testing-mock-child-components.md) for detailed guide.

### Error: "getIntl is not defined"

**Problem:** Missing `getIntl` in UmiJS mock.

**Solution:**
```tsx
jest.mock('@umijs/max', () => ({
  useIntl: () => ({ formatMessage: ({ id }) => id }),
  getIntl: () => ({ formatMessage: ({ id }) => id }), // ← Add this
  useDispatch: () => jest.fn(),
}));
```

See [testing-mock-getintl.md](./rules/testing-mock-getintl.md) for details.

### Error: "ReferenceError: FCM_ENV is not defined"

**Problem:** Global variables not defined in jest.config.ts.

**Solution:** Add all globals from `src/typings.d.ts` to `jest.config.ts`:
```typescript
globals: {
  FCM_ENV: 'FINVIET_DEV',
  SERVER_API: 'https://test-api.example.com',
  // ... all other globals
}
```

See [testing-jest-globals.md](./rules/testing-jest-globals.md) for complete list.

## Resources

- 📚 [Testing Best Practices Rules](./rules/)
- 📖 [React Testing Library Docs](https://testing-library.com/docs/react-testing-library/intro)
- 🎓 [Testing Best Practices Agent](./AGENTS.md)
- 📝 [Rule Template](./rules/_template.md)

## Summary

**Golden Rule:** Write tests that give you confidence the UI works correctly from a user's perspective.

1. Test DOM first
2. Use semantic queries
3. Wait for async operations
4. Mock external dependencies
5. Group tests logically
6. Keep tests simple and focused

Your tests should answer: "Does this work for users?" not "Does this work internally?"
