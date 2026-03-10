---
title: Test DOM Rendering First
impact: CRITICAL
impactDescription: Ensures UI correctness and catches 80% of visual bugs early
tags: testing, dom, react-testing-library, unit-test, best-practice
---

## Test DOM Rendering First

**Impact: CRITICAL (Ensures UI correctness and catches 80% of visual bugs early)**

Always write unit tests that verify correct DOM rendering as the first priority. This ensures that the UI structure, key elements, and user-facing content are present and correct before testing logic, interactions, or side effects.

**Why this matters:**
- Catches regressions in UI structure early in development
- Ensures accessibility and user expectations are met
- Provides a stable foundation for further logic and interaction tests
- Follows React Testing Library's guiding principle: "The more your tests resemble the way your software is used, the more confidence they can give you"

**Incorrect (testing implementation details or logic first):**

```tsx
// Bad: Only tests internal state or function calls
describe('CompanyList', () => {
  it('should call queryCompanies', () => {
    const spy = jest.spyOn(api, 'queryCompanies')
    render(<CompanyList />)
    expect(spy).toHaveBeenCalled()
  })
  
  it('should have correct state', () => {
    const wrapper = mount(<CompanyList />)
    expect(wrapper.state('loading')).toBe(false)
  })
})
```

**Correct (test DOM structure and visible content first):**

```tsx
// Good: Test what users see - DOM elements and content
describe('CompanyList', () => {
  it('should render table with header', () => {
    render(<CompanyList />)
    
    // Test main container exists
    expect(screen.getByRole('table')).toBeInTheDocument()
    
    // Test header title is visible
    expect(screen.getByText(/danh sách công ty|company list/i)).toBeInTheDocument()
  })
  
  it('should render create button in toolbar', () => {
    render(<CompanyList />)
    
    // Test toolbar action button
    expect(screen.getByRole('button', { name: /tạo|create/i })).toBeInTheDocument()
  })
  
  it('should render search input', () => {
    render(<CompanyList />)
    
    // Test search field is present
    expect(screen.getByPlaceholderText(/tìm kiếm|search/i)).toBeInTheDocument()
  })
})
```

**Advanced example with user interactions after DOM verification:**

```tsx
describe('CompanyList', () => {
  // Step 1: Test DOM first
  it('should render correctly with all main elements', () => {
    render(<CompanyList />)
    expect(screen.getByRole('table')).toBeInTheDocument()
    expect(screen.getByText(/company list/i)).toBeInTheDocument()
    expect(screen.getByRole('button', { name: /create/i })).toBeInTheDocument()
  })
  
  // Step 2: Then test interactions
  it('should open create modal when clicking create button', async () => {
    render(<CompanyList />)
    const createButton = screen.getByRole('button', { name: /create/i })
    
    await userEvent.click(createButton)
    
    expect(screen.getByRole('dialog')).toBeInTheDocument()
    expect(screen.getByText(/new company/i)).toBeInTheDocument()
  })
  
  // Step 3: Test data loading and display
  it('should display company data in table rows', async () => {
    const mockData = [
      { id: 1, name: 'Company A', code: 'CA001' },
      { id: 2, name: 'Company B', code: 'CB002' }
    ]
    
    jest.spyOn(api, 'queryCompanies').mockResolvedValue({ data: mockData })
    
    render(<CompanyList />)
    
    // Wait for data to load and render
    expect(await screen.findByText('Company A')).toBeInTheDocument()
    expect(screen.getByText('Company B')).toBeInTheDocument()
    expect(screen.getByText('CA001')).toBeInTheDocument()
  })
})
```

**Testing priorities in order:**

1. **DOM Structure** - Main containers, tables, forms exist
2. **Visible Content** - Headers, labels, buttons with correct text
3. **User Interactions** - Clicks, inputs, navigation work as expected
4. **Data Display** - API data renders correctly in the UI
5. **Edge Cases** - Loading states, errors, empty states
6. **Implementation Details** (if necessary) - Internal state, function calls

Reference: [React Testing Library - Guiding Principles](https://testing-library.com/docs/guiding-principles)
