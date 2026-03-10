---
title: Mock Child Components Using testid Pattern
impact: CRITICAL
impactDescription: Prevents "Element type is invalid" errors when testing components with complex children
tags: testing, mock, components, troubleshooting, testid
---

## Mock Child Components Using testid Pattern

**Impact: CRITICAL (Prevents render failures in tests)**

When you encounter "Element type is invalid: expected a string... but got: undefined" errors, it means a child component is trying to use another component that isn't properly mocked in your test. Use the `testid` pattern for simple, maintainable mocks.

**Common Error:**

```
Error: Element type is invalid: expected a string (for built-in components) 
or a class/function (for composite components) but got: undefined. 
You likely forgot to export your component from the file it's defined in, 
or you might have mixed up default and named imports.
```

**Why this happens:**
- Component imports child components that aren't mocked
- Test environment doesn't have these dependencies available
- Common culprits: Framework components, permission wrappers, custom components

**Troubleshooting Steps:**

1. **Read the error message** - Identifies which component has the problem
2. **Find that component file** - Look at its imports
3. **Mock missing dependencies** - Add simple mocks using `testid` pattern

**Simple Mock Pattern (Using testid):**

```tsx
// Bad: Complex mock trying to replicate behavior
jest.mock('@/components/MyComponent', () => ({
  __esModule: true,
  default: ({ data }) => (
    <div>
      <span>{data.name}</span>
      <span>{data.id}</span>
      {/* Complex implementation */}
    </div>
  ),
}));

// Good: Simple mock using testid
jest.mock('@/components/MyComponent', () => ({
  __esModule: true,
  default: () => <div data-testid="mock-my-component" />,
}));
```

**Why testid pattern is better:**
- ✅ Fast to write and maintain
- ✅ Hard to break (doesn't replicate real behavior)
- ✅ Forces you to test component integration separately
- ✅ Clear what's mocked in the test

**Common Components to Mock:**

### 1. Permission Wrapper Component

```tsx
jest.mock('@/components/AccessComp', () => ({
  __esModule: true,
  default: ({ children }: { children: React.ReactNode }) => <>{children}</>,
}));
```

### 2. Dialog/Modal Component

```tsx
jest.mock('@/components/MyModal', () => ({
  __esModule: true,
  default: () => <div data-testid="mock-modal" />,
}));
```

### 3. Complex Form Component

```tsx
jest.mock('@/components/MyForm', () => ({
  __esModule: true,
  default: () => <div data-testid="mock-form" />,
}));
```

### 4. Header/Toolbar Components

```tsx
jest.mock('@/components/Toolbar', () => ({
  __esModule: true,
  default: () => <div data-testid="mock-toolbar" />,
}));
```

**Complete Example Pattern:**

```tsx
// Rarely needed, but if Ant Design icons cause issues:
jest.mock('@ant-design/icons', () => ({
  PlusOutlined: () => <span data-testid="plus-icon">+</span>,
  EditTwoTone: () => <span data-testid="edit-icon">Edit</span>,
}));
```

**Complete Example - CompanyList Test:**

```tsx
import React from 'react';
import { render, screen, waitFor } from '@testing-library/react';
import CompanyList from '@/pages/Admin/Company/components/CompanyList';
import { queryCompanies } from '@/pages/Admin/Company/service';

// Mock API service
jest.mock('@/pages/Admin/Company/service');

// Mock ALL UmiJS exports
jest.mock('@umijs/max', () => ({
  useIntl: () => ({
    formatMessage: ({ id }: { id: string }) => id,
  }),
  getIntl: () => ({
    formatMessage: ({ id }: { id: string }) => id,
  }),
  useDispatch: () => jest.fn(),
  FormattedMessage: ({ id, defaultMessage }: { id: string; defaultMessage?: string }) => (
    <span>{defaultMessage || id}</span>
  ),
}));

// Mock Access component
jest.mock('@/components/Access', () => ({
  __esModule: true,
  default: () => ({
    accessible: () => true,
  }),
}));

// Mock AccessComp (used by CreateCompany)
jest.mock('@/components/Access/AccessComp', () => ({
  __esModule: true,
  default: ({ children }: { children: React.ReactNode }) => <>{children}</>,
}));

const mockedQueryCompanies = queryCompanies as jest.MockedFunction<typeof queryCompanies>;

```

**Complete Example Pattern:**

```tsx
import React from 'react';
import { render, screen } from '@testing-library/react';
import MyListComponent from '@/pages/MyList';
import { queryData } from '@/pages/MyList/service';

// Mock API service
jest.mock('@/pages/MyList/service');

// Mock child components - use testid pattern
jest.mock('@/components/Toolbar', () => ({
  __esModule: true,
  default: () => <div data-testid="mock-toolbar" />,
}));

jest.mock('@/components/Modal', () => ({
  __esModule: true,
  default: () => <div data-testid="mock-modal" />,
}));

jest.mock('@/components/AccessComp', () => ({
  __esModule: true,
  default: ({ children }: { children: React.ReactNode }) => <>{children}</>,
}));

describe('MyListComponent', () => {
  it('should render component', () => {
    render(<MyListComponent />);
    // Verify component rendered
    expect(screen.getByTestId('mock-toolbar')).toBeInTheDocument();
  });
});
```

**Testing Component Integration Separately:**

Don't test the mocked child behavior in the parent test. Instead:

```tsx
// parent.test.tsx - Just verify the mock exists
it('should render toolbar', () => {
  render(<ParentComponent />);
  expect(screen.getByTestId('mock-toolbar')).toBeInTheDocument();
});

// toolbar.test.tsx - Test toolbar behavior separately
it('should handle toolbar click', () => {
  render(<Toolbar />);
  userEvent.click(screen.getByRole('button'));
  // Test actual toolbar behavior
});
```

**Migration Path:**

If you have an existing complex mock:

```tsx
// Old: Complex mock (avoid)
jest.mock('@/components/Toolbar', () => ({
  default: ({ onSave, onCancel }) => (
    <div>
      <button onClick={onSave}>Save</button>
      <button onClick={onCancel}>Cancel</button>
    </div>
  ),
}));

// New: Simple testid mock (preferred)
jest.mock('@/components/Toolbar', () => ({
  __esModule: true,
  default: () => <div data-testid="mock-toolbar" />,
}));
```

**When NOT to Use testid Mock:**

Only use full mock implementation if:
- Parent component calls callback prop and test **must** verify it
- Component has complex setup logic in child
- Integration test specifically requires child behavior

In these cases, still prefer to test the integration separately rather than test child behavior through parent.

**Debugging Checklist:**

- [ ] Read error message - note which component has the problem
- [ ] Find that component file
- [ ] Check ALL its imports
- [ ] Mock each external dependency (API, components, hooks)
- [ ] Start with testid pattern, only add complexity if needed

Reference: [React Testing Library - Common Errors](https://testing-library.com/docs/react-testing-library/migrate-from-enzyme#errors-that-might-be-thrown)
