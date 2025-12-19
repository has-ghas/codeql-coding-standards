---
mode: agent
---

# Rule Package Development Workflow

This prompt guides the development of CodeQL query rule packages for coding standards compliance.

## Rule Package Process

### 1. Rule Package Description Generation

Generate a rule package description file for a specific rule package:

```bash
python3.9 scripts/generate_rules/generate_package_description.py <language> <rule_package_name>
```

This creates `rule_packages/<language>/<rule_package_name>.json`

### 2. Rule Package Description Review

Review and update the generated JSON file for each rule:

**Required Properties:**
- `description` - Must not be empty, must end with a full stop. Explains *why* this is a problem and the consequences.
- `kind` - Either `problem` or `path-problem` (for queries using path explanations).
- `name` - Single sentence, max 100 characters, must NOT end with a full stop.
- `precision` - Set to: `very-high`, `high`, `medium`, or `low`.
- `severity` - Set based on impact:
  - `error` - Direct security vulnerability or causes bugs/crashes
  - `warning` - Could indirectly lead to security issues or bugs
  - `recommendation` - Primarily stylistic or maintainability
- `short_name` - PascalCase, max 50 characters, no spaces. Used for filenames and query IDs.
- `tags` - At least one from: `correctness`, `security`, `readability`, `maintainability`, `performance`, `concurrency`

**Validation:**

```bash
python3.9 scripts/validate-rule-package.py <rule_package_name>
```

### 3. Rule Package File Generation

Ensure the `codeql-coding-standards-help` repository is cloned as a sibling and on the correct branch.

Generate rule package files:

```bash
python3.9 scripts/generate_rules/generate_package_files.py <language> <rule_package_name>
```

**Generated Files:**
- `<lang>/<standard>/src/rules/<rule-id>/<query.short_name>.ql` - Query file with metadata
- `<lang>/<standard>/src/rules/<rule-id>/<query.short_name>.md` - Help file (may be in help repo)
- `<lang>/<standard>/test/rules/<rule-id>/test.{c,cpp}` - Empty test file
- `<lang>/<standard>/test/rules/<rule-id>/<query.short_name>.qlref` - Query reference
- `<lang>/<standard>/test/rules/<rule-id>/<query.short_name>.expected` - Expected results

## Query Implementation Requirements

**Structure:**
- Organize complex queries into helper predicates
- Use external predicates like `selectedSourceFiles()` for configurability
- Include fallback logic for unit testing

**Testing:**
- Create both COMPLIANT and NON_COMPLIANT test cases
- Comment each test case clearly
- Update `.expected` files when query behavior changes
- Never create tests that depend on external resources

**Best Practices:**
- Maximize code sharing between related rules
- Follow consistent patterns across languages
- Use descriptive query names
- Include appropriate in-query comments
- No trailing whitespace

## Commands Reference

**Python Environment Setup:**

```bash
python3.9 -mvenv scripts/.venv
. scripts/.venv/bin/activate
pip3.9 install -r scripts/requirements.txt
```

**Testing:**

```bash
codeql test run <test-directory>
```

**Validation:**

```bash
python3.9 scripts/validate-rule-package.py <rule_package_name>
```
