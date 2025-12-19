---
applyTo: 'cpp/cert/**'
description: 'Instructions specific to CERT C++ Secure Coding Standard implementation'
---

# CERT C++ Secure Coding Standard Instructions

## Standard Context

You are implementing queries for the CERT C++ Secure Coding Standard published by the Software Engineering Institute (SEI) at Carnegie Mellon University. This standard focuses on security vulnerabilities and undefined behavior.

## CERT C++ Specific Requirements

- ALWAYS use the rule ID from the CERT standard (e.g., ERR54-CPP, MEM51-CPP)
- ALWAYS reference the CERT C++ Secure Coding Standard for rule details
- ALWAYS consider the severity level (Low, Medium, High)
- ALWAYS consider the likelihood of exploitation (Unlikely, Probable, Likely)
- ALWAYS review the "Automated Detection" section of the rule

## Rule Structure

CERT rules follow this naming pattern:
- 3-letter category code (e.g., ERR, MEM, DCL)
- 2-digit rule number
- `-CPP` suffix

**Common Categories:**
- **DCL** - Declarations and Initialization
- **EXP** - Expressions
- **INT** - Integers
- **FIO** - Input/Output
- **MEM** - Memory Management
- **ERR** - Error Handling
- **OOP** - Object Oriented Programming
- **CTR** - Containers
- **STR** - Strings

## Security Focus

CERT queries prioritize:
1. **Security vulnerabilities** - Buffer overflows, injection flaws, etc.
2. **Undefined behavior** - Operations not defined by C++ standard
3. **Implementation-defined behavior** - Behavior that varies by compiler

## Example CERT Query

```ql
/**
 * @name Do not access a closed file
 * @description Accessing a file after it has been closed leads to undefined behavior.
 * @kind problem
 * @id cpp/cert/err54-cpp
 * @precision high
 * @problem.severity error
 * @tags correctness
 *       security
 */

import cpp

from FunctionCall fc, Variable v
where
  exists(FunctionCall close |
    close.getTarget().hasName("fclose") and
    close.getArgument(0) = v.getAnAccess() and
    fc.getArgument(0) = v.getAnAccess() and
    close.getControlFlowScope() = fc.getControlFlowScope() and
    close.getLocation().isBefore(fc.getLocation())
  )
select fc, "File operation on closed file."
```

## Severity and Priority

Map CERT severity to CodeQL severity:
- **High severity + Likely** → `@problem.severity error`
- **Medium severity or Probable** → `@problem.severity warning`
- **Low severity or Unlikely** → `@problem.severity recommendation`

## CERT Help Files

CERT help files should:
- Reference the specific CERT rule ID
- Include the risk assessment (severity, likelihood, remediation cost)
- Provide noncompliant and compliant code examples from CERT
- Link to the official CERT rule page

## Risk Assessment

Include in query help files:
- **Severity** - Potential security impact
- **Likelihood** - Probability of exploitation
- **Remediation Cost** - Effort required to fix

## Common CERT Patterns

1. **Resource Management** - File handles, memory, locks
2. **Input Validation** - Bounds checking, sanitization
3. **Integer Safety** - Overflow, sign conversion
4. **Concurrency** - Data races, deadlocks
5. **API Misuse** - Incorrect library function usage
