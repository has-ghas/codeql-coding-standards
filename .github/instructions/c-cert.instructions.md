---
applyTo: 'c/cert/**'
description: 'Instructions specific to CERT C Secure Coding Standard implementation'
---

# CERT C Secure Coding Standard Instructions

## Standard Context

You are implementing queries for the CERT C Secure Coding Standard published by SEI. This standard focuses on preventing security vulnerabilities in C programs.

## CERT C Specific Requirements

- ALWAYS use the rule ID from the CERT standard (e.g., ERR33-C, MEM31-C)
- ALWAYS reference the CERT C Secure Coding Standard for rule details
- ALWAYS consider the severity level (Low, Medium, High)
- ALWAYS consider the likelihood of exploitation (Unlikely, Probable, Likely)
- ALWAYS review the "Automated Detection" section of the rule
- ALWAYS account for both C99 and C11 features

## Rule Structure

CERT C rules follow this naming pattern:
- 3-letter category code (e.g., ERR, MEM, ARR)
- 2-digit rule number
- `-C` suffix

**Common Categories:**
- **ARR** - Arrays
- **DCL** - Declarations and Initialization
- **ENV** - Environment
- **ERR** - Error Handling
- **FIO** - File I/O
- **INT** - Integers
- **MEM** - Memory Management
- **MSC** - Miscellaneous
- **SIG** - Signals
- **STR** - String Handling

## Security Focus

CERT C queries prioritize:
1. **Buffer overflows** - Array bounds violations
2. **Integer vulnerabilities** - Overflow, wraparound, truncation
3. **Memory safety** - Use-after-free, double-free, leaks
4. **Format string vulnerabilities** - Uncontrolled format strings
5. **Race conditions** - TOCTOU, signal handler safety

## Example CERT C Query

```ql
/**
 * @name Detect and handle standard library errors
 * @description Failing to detect errors from standard library functions can lead to unexpected behavior.
 * @kind problem
 * @id c/cert/err33-c
 * @precision high
 * @problem.severity error
 * @tags correctness
 *       security
 */

import c

from FunctionCall fc
where
  fc.getTarget().hasName("malloc") and
  not exists(EqualityOperation eo |
    eo.getAnOperand() = fc and
    eo.getAnOperand().getValue().toInt() = 0
  )
select fc, "Return value of malloc not checked for NULL."
```

## C-Specific Security Concerns

1. **No bounds checking** - C arrays don't track size
2. **Manual memory management** - malloc/free errors
3. **Null-terminated strings** - Buffer overflow risks
4. **Pointer arithmetic** - Easy to get wrong
5. **Variadic functions** - Type safety issues

## Severity and Priority

Map CERT severity to CodeQL severity:
- **High severity + Likely** → `@problem.severity error`
- **Medium severity or Probable** → `@problem.severity warning`
- **Low severity or Unlikely** → `@problem.severity recommendation`

## CERT C Help Files

CERT C help files should:
- Reference the specific CERT rule ID
- Include the risk assessment (severity, likelihood, remediation cost)
- Distinguish between C99 and C11 considerations where applicable
- Provide noncompliant and compliant code examples
- Link to the official CERT rule page

## Common CERT C Patterns

1. **Array Safety** - Bounds checking, buffer overflows
2. **String Safety** - strncpy vs strcpy, null termination
3. **Integer Safety** - Overflow detection and prevention
4. **Error Handling** - Check all return values
5. **Signal Safety** - Async-signal-safe functions only

## Standard Library Functions

Pay special attention to:
- Functions with `_s` (secure) variants (C11 Annex K)
- Functions that don't null-terminate (strncpy)
- Functions that can overflow (sprintf, strcpy)
- Functions with platform-specific behavior
