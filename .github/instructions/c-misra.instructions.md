---
applyTo: 'c/misra/**'
description: 'Instructions specific to MISRA C coding standard implementation'
---

# MISRA C Coding Standard Instructions

## Standard Context

You are implementing queries for the MISRA C coding standard for safety-critical C systems. The repository supports C99 and C11 standards.

## MISRA C Specific Requirements

- ALWAYS use the MISRA rule ID format from the specific MISRA C version
- ALWAYS reference the specific MISRA C standard version (MISRA C:2012, etc.)
- ALWAYS consider the rule category (Required, Advisory, Mandatory)
- ALWAYS consider the decidability (Decidable, Undecidable)
- ALWAYS follow MISRA Compliance 2020 requirements for deviations
- ALWAYS distinguish between C99 and C11 where behavior differs

## Rule Categories

**Categories:**
- **Mandatory** - Must be followed with no deviations
- **Required** - Must be followed unless formally deviated
- **Advisory** - Recommended to follow

**Decidability:**
- **Decidable** - Can be completely checked by static analysis
- **Undecidable** - Requires human judgment or runtime information

## MISRA C Specific Patterns

1. **Language Subset** - Restricts certain C features
2. **Type Safety** - Strong typing, explicit conversions
3. **Pointer Safety** - Strict pointer rules
4. **Preprocessor** - Limited macro usage
5. **Dead Code** - No unreachable code
6. **Control Flow** - Structured programming

## Example MISRA C Query

```ql
/**
 * @name The goto statement shall not be used
 * @description Use of goto makes code difficult to understand and maintain.
 * @kind problem
 * @id c/misra/no-goto-statement
 * @precision very-high
 * @problem.severity warning
 * @tags maintainability
 */

import c

from GotoStmt g
select g, "Use of goto statement."
```

## MISRA C:2012 Specific Considerations

**Directives vs Rules:**
- **Directives** - Process-oriented requirements
- **Rules** - Code-level requirements

**Amendment 1 and 2:**
- Track which amendment introduced changes
- Note version-specific requirements

## Help Files

MISRA C help files are in the `codeql-coding-standards-help` repository and must:
- Reference the specific MISRA C rule number
- Include the MISRA C version
- Mark the category (Mandatory, Required, Advisory)
- Mark decidability (Decidable, Undecidable)
- Explain the safety rationale
- Provide compliant and non-compliant C examples

## Query Suites

MISRA C query suites:
- `misra-default.qls` - All decidable rules
- Category-based suites (mandatory only, required, advisory)
- Amendment-specific suites
- Custom compliance suites

## Deviation Support

Queries should support:
- Inline deviation comments (`/* MISRA Deviation */`)
- Deviation record files
- Deviation reporting in compliance reports
- Deviation permit tracking

## C99 vs C11 Differences

Account for differences between C99 and C11:
- VLA (Variable Length Arrays) - Mandatory in C99, optional in C11
- `gets()` function - Deprecated in C11
- `_Alignas`, `_Alignof` - New in C11
- `_Generic` - New in C11
- Anonymous structures/unions - New in C11

## Common MISRA C Patterns

1. **Restricted Language Features** - No goto, no recursion (some rules)
2. **Essential Type Model** - Complex type compatibility rules
3. **Side Effects** - Controlled evaluation order
4. **Expression Complexity** - Limited nesting
5. **Object Lifetime** - Clear initialization and scope

## MISRA Compliance 2020

Support requirements:
- Guideline Recategorization
- Guideline Enforcement Plan
- Deviation Records with permits
- Compliance Summary Reports
- Tool confidence levels
