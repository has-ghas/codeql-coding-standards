---
applyTo: 'cpp/autosar/**'
description: 'Instructions specific to AUTOSAR C++14 coding standard implementation'
---

# AUTOSAR C++14 Coding Standard Instructions

## Standard Context

You are implementing queries for the AUTOSAR (AUTomotive Open System ARchitecture) C++14 coding standard. This standard is designed for safety-critical automotive software development.

## AUTOSAR Specific Requirements

- ALWAYS use rule ID format `A<chapter>-<section>-<rule>` (e.g., A15-1-1)
- ALWAYS reference the AUTOSAR C++14 standard document for rule interpretation
- ALWAYS consider the rule's obligation level (required, advisory, document)
- ALWAYS consider the enforcement category (automated, partially automated, manual)
- ALWAYS account for ISO 26262 functional safety requirements

## Rule Categorization

**Obligations:**
- **Required** - Must be followed, deviations require formal justification
- **Advisory** - Recommended, but may be deviated with less formality
- **Document** - Must be documented but not necessarily enforced

**Enforcement:**
- **Automated** - Can be fully checked by static analysis
- **Partially Automated** - Some aspects can be checked automatically
- **Manual** - Requires human review

## AUTOSAR Specific Patterns

1. **Type Safety** - Strong emphasis on type safety and avoiding implicit conversions
2. **Resource Management** - RAII patterns, no naked new/delete
3. **Exception Safety** - Only throw std::exception derivatives
4. **Const Correctness** - Extensive use of const
5. **Template Usage** - Restricted template metaprogramming

## Example AUTOSAR Query

```ql
/**
 * @name Only instances of types derived from std::exception should be thrown
 * @description Throwing types not derived from std::exception can lead to developer confusion.
 * @kind problem
 * @id cpp/autosar/only-throw-std-exception-derived-types
 * @precision very-high
 * @problem.severity recommendation
 * @tags maintainability
 */

import cpp

from ThrowExpr te, Type t
where
  t = te.getExpr().getType() and
  not exists(Class exception |
    exception.hasQualifiedName("std", "exception") and
    t.(Class).derivesFrom*(exception)
  )
select te, "Thrown type is not derived from std::exception."
```

## AUTOSAR Help Files

AUTOSAR help files are stored in the `codeql-coding-standards-help` repository and must:
- Reference the specific AUTOSAR rule number
- Explain the safety rationale
- Provide compliant and non-compliant code examples
- Link to relevant sections of the AUTOSAR standard

## Query Suites

AUTOSAR queries can be organized into suites:
- `autosar-default.qls` - All automated rules
- Custom suites for specific AUTOSAR compliance levels
- Can filter by obligation or enforcement category

## ISO 26262 Compliance

When implementing AUTOSAR queries for ISO 26262:
- Consider ASIL (Automotive Safety Integrity Level) requirements
- Ensure queries support tool qualification requirements
- Document any limitations in automated detection
- Support deviation recording and reporting
