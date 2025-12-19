---
applyTo: 'cpp/**/*.ql'
description: 'Instructions for C++ CodeQL query development across all standards (AUTOSAR, CERT, MISRA)'
---

# C++ CodeQL Query Development Instructions

## Language Context

You are working with C++14 as standardized by ISO/IEC 14882:2014.

## ALWAYS Requirements

- ALWAYS use `import cpp` in query files
- ALWAYS follow the query metadata standards documented in [repository-architecture.prompt.md](../prompts/repository-architecture.prompt.md)
- ALWAYS create test cases with both COMPLIANT and NON_COMPLIANT examples
- ALWAYS run `codeql test run` before committing changes
- ALWAYS update `.expected` files when query behavior changes
- ALWAYS use PascalCase for query short names
- ALWAYS end `@description` metadata with a period
- ALWAYS ensure `@name` metadata does NOT end with a period
- ALWAYS validate rule package descriptions with `python3.9 scripts/validate-rule-package.py`
- ALWAYS review [development handbook](../../docs/development_handbook.md) for process guidance

## PREFERENCES

- PREFER using predicates from `cpp/common/src/codingstandards/cpp/` shared libraries
- PREFER organizing complex queries with helper predicates
- PREFER `path-problem` queries for data flow issues
- PREFER specific error messages that explain the violation clearly
- PREFER test files under 100 lines for maintainability
- PREFER query implementations that minimize false positives

## NEVER Constraints

- NEVER create queries without corresponding unit tests
- NEVER leave trailing whitespace in query or test files
- NEVER modify query behavior without updating expected results
- NEVER commit queries that fail compilation or tests
- NEVER hardcode file paths in queries
- NEVER create test files depending on external resources
- NEVER omit required query metadata annotations

## C++ Specific Patterns

**Common C++ Coding Standard Patterns:**

1. **Exception Handling** - Queries about throw/catch, exception specifications
2. **Memory Management** - New/delete, smart pointers, RAII
3. **Type Safety** - Casts, type conversions, template usage
4. **Object Oriented** - Inheritance, virtual functions, constructors/destructors
5. **Concurrency** - Thread safety, race conditions, synchronization

**Example Query Structure:**

```ql
/**
 * @name Unsafe exception handling
 * @description Catching exceptions by value can lead to object slicing.
 * @kind problem
 * @id cpp/autosar/catch-by-value
 * @precision very-high
 * @problem.severity warning
 * @tags correctness
 */

import cpp

from CatchBlock cb, Type t
where
  t = cb.getParameter().getType() and
  not t instanceof ReferenceType
select cb, "Exception caught by value instead of by reference."
```

## Testing Standards for C++

**Test file structure:**

```cpp
// COMPLIANT: Proper exception handling
try {
  riskyOperation();
} catch (const std::exception& e) {
  handleError(e);
}

// NON_COMPLIANT: Catching by value causes slicing
try {
  riskyOperation();
} catch (std::exception e) {  // Should flag this line
  handleError(e);
}
```

## Standard Library Usage

When writing queries involving C++ standard library:
- Use `std::` namespace appropriately
- Consider both C++11 and C++14 features
- Account for template instantiations
- Handle standard exceptions properly
