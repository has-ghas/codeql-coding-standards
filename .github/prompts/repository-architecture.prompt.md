---
mode: agent
---

# CodeQL Standards Architecture

This prompt provides context on the codeql-coding-standards repository architecture.

## Repository Structure

```
<lang>/                    # Language directory (c, cpp)
  <standard>/             # Standard directory (autosar, cert, misra)
    src/
      rules/
        <rule-id>/
          <query-short-name>.ql    # Query implementation
          <query-short-name>.md    # Query help file
      codeql-suites/
        <standard>-default.qls     # Query suite definitions
      qlpack.yml                   # CodeQL pack definition
    test/
      rules/
        <rule-id>/
          test.{c,cpp}             # Test source code
          <query-short-name>.expected  # Expected results
          <query-short-name>.qlref     # Query reference
      qlpack.yml                   # Test pack definition
  common/
    src/
      codingstandards/
        <lang>/                    # Shared libraries
      qlpack.yml
    test/
      qlpack.yml
```

## Supported Standards

**C++ (cpp/):**
- AUTOSAR C++14
- CERT C++
- MISRA C++

**C (c/):**
- CERT C
- MISRA C (C99, C11)

## Shared Libraries

The `common/` pack provides:
- Reusable predicates across standards
- Shared data flow libraries
- Common taint tracking
- Utility functions
- Language-specific abstractions

## Rule Organization

**Rules CSV:**
- `rules.csv` - Canonical rule list with metadata
- `rule_packages/` - Rule package descriptions
- `amendments.csv` - Rule amendments and updates

**Rule Packages:**
Rule packages group related rules for implementation:
- Exceptions
- Naming
- Pointers
- Types
- Memory
- Concurrency
- etc.

## Query Suites

Query suites enable selective execution:
- `<standard>-default.qls` - Default rules for standard
- Custom suites for specific use cases
- Can include/exclude rules by tags or IDs

## CodeQL Packs

**Source Packs:**
- Contain query implementations
- Depend on common libraries
- Include metadata and help files

**Test Packs:**
- Contain unit tests for queries
- Use `.qlref` to reference queries
- Include test source and expected results

## File Naming Conventions

**Query files:**
- `<PascalCaseShortName>.ql`
- Must match `short_name` from rule package

**Test files:**
- `test.{c,cpp}` - Test source code
- `<PascalCaseShortName>.expected` - Expected results
- `<PascalCaseShortName>.qlref` - Query reference

## Metadata Standards

**Required query metadata:**
```ql
/**
 * @name [Human readable name]
 * @description [Why this is a problem - ends with period]
 * @kind problem
 * @id <standard>/<rule-id>
 * @precision [very-high|high|medium|low]
 * @problem.severity [error|warning|recommendation]
 * @tags [list of applicable tags]
 */
```

**Rule ID format:**
- AUTOSAR: `A<chapter>-<section>-<rule>` (e.g., A15-1-1)
- CERT C++: Rule ID from standard (e.g., ERR54-CPP)
- CERT C: Rule ID from standard (e.g., ERR33-C)
- MISRA: Rule format from standard
