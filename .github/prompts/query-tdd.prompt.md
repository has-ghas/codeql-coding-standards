---
mode: agent
---

# Query Test-Driven Development

This prompt guides test-driven development of CodeQL queries for coding standards.

## TDD Workflow

### Phase 1: Create Test Cases

Create test code with both COMPLIANT and NON_COMPLIANT examples:

**Requirements:**
- At least 2 COMPLIANT cases (should NOT be flagged)
- At least 2 NON_COMPLIANT cases (SHOULD be flagged)
- Clear comments marking each section
- Realistic patterns for the target language
- Test file under 100 lines for readability

**Example markers:**

```cpp
// COMPLIANT: Safe pattern following coding standard
void safeFunction() {
  // implementation
}

// NON_COMPLIANT: Violates coding standard rule
void unsafeFunction() {
  // problematic implementation
}
```

### Phase 2: Define Expected Results

Create `.expected` file specifying:
- Line numbers where alerts should appear
- Expected message text
- Path information (for `path-problem` queries)

### Phase 3: Implement Query

Write the CodeQL query following these principles:

**Query Structure:**
```ql
/**
 * @name [Query Name]
 * @description [Why this is a problem]
 * @kind problem
 * @id [standard]/[rule-id]
 * @precision [very-high|high|medium|low]
 * @severity [error|warning|recommendation]
 * @tags [correctness|security|readability|maintainability|performance|concurrency]
 */

import cpp

// Helper predicates
predicate isViolation(Element e) {
  // Implementation
}

// Main query
from Element e
where
  isViolation(e)
select e, "Alert message explaining the violation."
```

**Best Practices:**
- Start with simplest implementation
- Add complexity incrementally
- Test after each change
- Refactor for clarity

### Phase 4: Run Tests

**Run single test:**

```bash
codeql test run <lang>/<standard>/test/rules/<rule-id>/
```

**Run all tests:**

```bash
codeql test run <lang>/<standard>/test/
```

**Update expected results:**

```bash
codeql test run --show-extractor-output <test-directory>
```

### Phase 5: Iterate

**Red-Green-Refactor cycle:**
1. **Red** - Test fails (expected alerts missing or incorrect)
2. **Green** - Adjust query until test passes
3. **Refactor** - Improve query structure without changing behavior

**Common Issues:**
- Query too broad → Add constraints
- Query too narrow → Generalize predicates
- Performance issues → Optimize joins and predicates
- False positives → Add exception cases

## Test File Standards

**Naming:**
- `test.cpp` or `test.c` for test source
- `<query-short-name>.qlref` for query reference
- `<query-short-name>.expected` for expected results

**Comments:**
- Mark COMPLIANT cases clearly
- Mark NON_COMPLIANT cases with violation explanation
- Include edge cases and corner cases
- Document assumptions

**Coverage:**
- Test both presence and absence of violations
- Test boundary conditions
- Test interaction with language features
- Test different scopes (local, global, class members)
