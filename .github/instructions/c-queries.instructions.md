---
applyTo: 'c/**/*.ql'
description: 'Instructions for C CodeQL query development across all standards (CERT, MISRA)'
---

# C CodeQL Query Development Instructions

## Language Context

You are working with C99 (ISO/IEC 9899:1999) and C11 (ISO/IEC 9899:2011).

## ALWAYS Requirements

- ALWAYS use `import c` in query files (not `import cpp`)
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

- PREFER using predicates from `c/common/src/codingstandards/c/` shared libraries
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
- NEVER use C++ specific features (classes, templates, etc.)

## C Specific Patterns

**Common C Coding Standard Patterns:**

1. **Memory Safety** - Buffer overflows, pointer arithmetic, null dereference
2. **Integer Safety** - Overflow, underflow, division by zero, sign conversion
3. **Undefined Behavior** - Uninitialized variables, dangling pointers
4. **Type Safety** - Implicit conversions, pointer type compatibility
5. **Concurrency** - Data races, signal handler safety

**Example Query Structure:**

```ql
/**
 * @name Pointer arithmetic on null pointer
 * @description Performing pointer arithmetic on a null pointer is undefined behavior.
 * @kind problem
 * @id c/cert/null-pointer-arithmetic
 * @precision high
 * @problem.severity error
 * @tags correctness
 *       security
 */

import c

from PointerArithmeticExpr pae
where
  pae.getPointer().getValue().toInt() = 0
select pae, "Pointer arithmetic performed on null pointer."
```

## Testing Standards for C

**Test file structure:**

```c
#include <stdlib.h>

// COMPLIANT: Check for null before arithmetic
void safe_function(int *ptr, size_t offset) {
  if (ptr != NULL) {
    int *result = ptr + offset;
    // use result
  }
}

// NON_COMPLIANT: Arithmetic on potentially null pointer
void unsafe_function(int *ptr, size_t offset) {
  int *result = ptr + offset;  // Should flag this line
  // use result
}
```

## C Standard Library Usage

When writing queries involving C standard library:
- Consider both C99 and C11 features
- Account for platform-specific behavior
- Handle variadic functions appropriately
- Consider `_s` (secure) function variants where applicable
- Pay attention to `restrict` keyword usage

## C-Specific Considerations

- C does not have exceptions - focus on error codes and return values
- C does not have classes - focus on struct and function patterns
- Pay attention to VLA (Variable Length Array) usage
- Consider inline function implications
- Handle designated initializers (C99 feature)
