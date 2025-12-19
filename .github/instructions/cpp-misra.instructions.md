---
applyTo: 'cpp/misra/**'
description: 'Instructions specific to MISRA C++ coding standard implementation'
---

# MISRA C++ Coding Standard Instructions

## Standard Context

You are implementing queries for the MISRA C++ coding standard, developed by the Motor Industry Software Reliability Association for safety-critical systems.

## MISRA C++ Specific Requirements

- ALWAYS use the MISRA rule ID format (varies by MISRA version)
- ALWAYS reference the specific MISRA C++ standard version
- ALWAYS consider the rule category (Required, Advisory, Mandatory)
- ALWAYS consider the decidability (Decidable, Undecidable)
- ALWAYS follow MISRA Compliance 2020 requirements for deviations

## Rule Categories

**Categories:**
- **Mandatory** - Must be followed with no deviations
- **Required** - Must be followed unless formally deviated
- **Advisory** - Recommended to follow

**Decidability:**
- **Decidable** - Can be completely checked by static analysis
- **Undecidable** - Requires human judgment or runtime information

## MISRA Specific Patterns

1. **Language Subset** - Restricts certain C++ features
2. **Type Safety** - Strong typing rules
3. **Pointer Usage** - Strict pointer safety rules
4. **Preprocessor** - Limitations on macro usage
5. **Naming and Style** - Coding conventions

## Example MISRA Query

```ql
/**
 * @name Functions shall not be declared at block scope
 * @description Declaring functions at block scope can lead to confusion about scope and linkage.
 * @kind problem
 * @id cpp/misra/functions-not-declared-at-block-scope
 * @precision very-high
 * @problem.severity warning
 * @tags maintainability
 */

import cpp

from Function f
where
  f.getBlock().getEnclosingFunction().exists()
select f, "Function declared at block scope."
```

## MISRA Compliance 2020

Support for MISRA Compliance 2020 includes:
- **Deviation Records** - Formal justification for rule violations
- **Guideline Recategorization** - Changing rule categories
- **Guideline Enforcement** - Which rules are enforced
- **Compliance Report** - Summary of analysis results

## Help Files

MISRA help files are in the `codeql-coding-standards-help` repository and must:
- Reference the specific MISRA rule number
- Explain the safety rationale
- Mark the category (Mandatory, Required, Advisory)
- Mark decidability (Decidable, Undecidable)
- Provide compliant and non-compliant examples

## Query Suites

MISRA query suites:
- `misra-default.qls` - All decidable rules
- Category-based suites (mandatory only, required, advisory)
- Custom suites for specific compliance requirements

## Deviation Support

Queries should support deviation mechanisms:
- Inline deviation comments
- Deviation record files
- Deviation reporting in analysis output

## Common MISRA Patterns

1. **Limited Language Features** - Restrictions on certain C++ constructs
2. **Strong Typing** - Explicit type conversions required
3. **Controlled Preprocessor** - Limited macro usage
4. **Naming Conventions** - Specific identifier patterns
5. **Resource Management** - Strict lifetime rules
