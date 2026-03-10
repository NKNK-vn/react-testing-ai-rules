# React Testing AI Rules

A GitHub Copilot customization package that provides expert guidance for writing high-quality React unit tests. This package includes skills, agents, and comprehensive testing best practices that automatically activate when you're writing tests in VS Code.

## 📋 What's Included

- **Testing Skill** - Automatic contextual help when editing test files
- **Testing Assistant Agent** - Expert AI agent specialized in React testing
- **Best Practice Rules** - Comprehensive guidelines for DOM-first testing
- **Ready-to-Use Patterns** - Common testing patterns and examples

## 🚀 Quick Start

### Installation

1. **Copy the package to your project:**

   ```bash
   # Option 1: Place in .github/skills/ (recommended)
   mkdir -p /path/to/your-project/.github/skills
   cp -r testing-best-practices /path/to/your-project/.github/skills/
   
   # Option 2: Place directly in .github/
   cp -r testing-best-practices /path/to/your-project/.github/
   ```

   **Recommended structure:**
   ```
   your-project/
   └── .github/
       └── skills/
           └── testing-best-practices/
               ├── SKILL.md
               ├── AGENTS.md
               ├── README.md
               ├── metadata.json
               └── rules/
   ```

2. **Verify GitHub Copilot recognizes the skill:**
   - Open any test file (e.g., `*.test.tsx`)
   - GitHub Copilot will automatically load the testing best practices
   - Look for improved test suggestions that follow DOM-first patterns
   - You can verify in Copilot settings that custom instructions are loaded

### Alternative: Direct Integration

You can also reference this skill from your existing GitHub Copilot configuration:

1. Create or edit `.github/copilot-instructions.md` in your project
2. Reference the skill files or copy their content
3. Customize the `applyTo` patterns if needed

## 📖 How to Use

### 1. Automatic Skill Activation

The testing skill automatically activates when you're working on:
- `**/*.test.{ts,tsx,js,jsx}` - Test files
- `**/*.spec.{ts,tsx,js,jsx}` - Spec files  
- `**/tests/**` - Files in tests directories
- `**/__tests__/**` - Files in __tests__ directories

**What you get:**
- DOM-first testing guidance
- Component mocking patterns using `data-testid`
- Testing priority checklists
- Common patterns and anti-patterns

### 2. Using the Testing Assistant Agent

Invoke the specialized testing agent for more complex tasks:

**In VS Code with GitHub Copilot:**
1. Open GitHub Copilot Chat
2. Type `@testing-assistant` followed by your request

**Example requests:**
```
@testing-assistant write tests for UserProfile component

@testing-assistant review these tests and suggest improvements

@testing-assistant how do I test a component that uses React Query?

@testing-assistant add tests for the loading and error states
```

**The agent will:**
- Follow DOM-first testing principles
- Structure tests with proper describe blocks
- Mock child components appropriately
- Test visible behavior before implementation details

### 3. Core Testing Principles

This package enforces a **DOM-First** testing approach:

#### ✅ Testing Priority Order

1. **DOM Structure** - Verify main elements render
2. **Visible Content** - Check text, labels, buttons
3. **User Interactions** - Test clicks, form inputs
4. **Data Display** - Verify API data renders
5. **Edge Cases** - Loading, errors, empty states
6. **Implementation Details** - Only when necessary

#### Example Test Structure

```tsx
describe('UserProfile', () => {
  // Group 1: DOM Rendering
  describe('DOM Rendering', () => {
    it('should render profile container', () => {
      render(<UserProfile userId="123" />);
      expect(screen.getByRole('main')).toBeInTheDocument();
    });
    
    it('should render user name heading', () => {
      render(<UserProfile userId="123" />);
      expect(screen.getByRole('heading', { name: /user profile/i })).toBeInTheDocument();
    });
  });
  
  // Group 2: Data Display
  describe('Data Display', () => {
    it('should display user data after loading', async () => {
      mockGetUser.mockResolvedValue({ name: 'John Doe', email: 'john@example.com' });
      render(<UserProfile userId="123" />);
      
      expect(await screen.findByText('John Doe')).toBeInTheDocument();
      expect(screen.getByText('john@example.com')).toBeInTheDocument();
    });
  });
  
  // Group 3: User Interactions
  describe('User Interactions', () => {
    it('should handle edit button click', async () => {
      render(<UserProfile userId="123" />);
      await userEvent.click(screen.getByRole('button', { name: /edit/i }));
      
      expect(screen.getByText('Edit Mode')).toBeInTheDocument();
    });
  });
});
```

## 🛠️ Common Patterns

### Mocking Child Components

Use the simple `data-testid` pattern:

```tsx
describe('ParentComponent', () => {
  // Mock complex child components
  jest.mock('@/components/ComplexModal', () => ({
    __esModule: true,
    default: () => <div data-testid="mock-complex-modal" />,
  }));

  it('should render with mocked child', () => {
    render(<ParentComponent />);
    expect(screen.getByTestId('mock-complex-modal')).toBeInTheDocument();
  });
});
```

### Testing Async Data Loading

```tsx
it('should display data after loading', async () => {
  mockFetchData.mockResolvedValue({ items: [{ id: 1, name: 'Item 1' }] });
  
  render(<DataList />);
  
  // Wait for data to appear
  expect(await screen.findByText('Item 1')).toBeInTheDocument();
});
```

### Testing User Interactions

```tsx
it('should handle form submission', async () => {
  const mockSubmit = jest.fn();
  render(<Form onSubmit={mockSubmit} />);
  
  await userEvent.type(screen.getByLabelText(/name/i), 'John Doe');
  await userEvent.click(screen.getByRole('button', { name: /submit/i }));
  
  expect(mockSubmit).toHaveBeenCalledWith({ name: 'John Doe' });
});
```

## 📚 Extending the Rules

### Adding New Rules

1. Navigate to `testing-best-practices/rules/`
2. Copy `_template.md` to `testing-your-rule.md`
3. Fill in the template:

   ```markdown
   ---
   title: Your Rule Title
   impact: HIGH|MEDIUM|LOW
   impactDescription: Brief description
   tags: react, testing, relevant-tags
   ---

   ## Your Rule Title

   Explanation of the rule...

   **Incorrect:**
   ```tsx
   // Bad example
   ```

   **Correct:**
   ```tsx
   // Good example
   ```

   Reference: [Docs](https://example.com)
   ```

4. The rule will automatically be included in the skill

### Customizing for Your Project

Edit `testing-best-practices/SKILL.md` or `AGENTS.md` to:
- Add project-specific patterns
- Include custom mocking strategies
- Add links to your team's documentation
- Adjust `applyTo` patterns for your file structure

## 🎯 Benefits

- **Consistent Testing** - All team members follow the same patterns
- **Faster Test Writing** - AI generates tests following best practices
- **Better Test Quality** - DOM-first approach catches real bugs
- **Reduced Code Review** - Tests follow agreed-upon standards
- **Self-Documenting** - Clear test structure shows intent

## 📄 License

This package is provided as-is for use with GitHub Copilot.

## 🤝 Contributing

To contribute new rules or improvements:
1. Add new rule files to `testing-best-practices/rules/`
2. Update `SKILL.md` with new patterns
3. Test with actual React components
4. Document examples clearly

## 📞 Support

For questions about:
- **GitHub Copilot** - See [official docs](https://docs.github.com/en/copilot)
- **React Testing Library** - See [testing-library.com](https://testing-library.com/)
- **This Package** - Review the rules in `testing-best-practices/rules/`
