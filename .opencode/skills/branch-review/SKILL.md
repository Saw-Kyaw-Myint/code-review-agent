# Skill: branch-review

## What I do

Review committed code changes between a base branch and current feature branch.

## Workflow

### Step 1: Ask for Base Branch

Always ask the user:

> "What is your original branch to review against?"

### Step 2: Identify Current Branch

Run `git branch --show-current` to get the feature branch name.


### Step 3: Get Committed Diff and Measure Size

1. Get changed files:

   ```bash
   git diff --name-only {base}..{feature}
   ```

2. Get total changed lines (insertions + deletions):

   ```bash
   git diff --numstat {base}..{feature} | awk '{sum+=$1+$2} END {print sum}'
   ```

3. Get file count:

   ```bash
   git diff --name-only {base}..{feature} | wc -l
   ```

### Step 4: Determine Review Mode

**Single diff review** when:

- Changed lines ≤ 500
- AND Changed files ≤ 10

```bash
git diff {base}..{feature} --
```

**File-based chunking** when:

- Changed lines > 500
- OR Changed files > 10

```bash
# For each changed file
git diff {base}..{feature} -- path/to/file.php
```

**Rules:**

- Skip `vendor/`, `node_modules/`, `ssl/kanri/vendor/` directories
- If a single file has > 500 changed lines, still review as one file (do not split)
- Report findings per file/chunk before proceeding to next


Report formatting violations separately from code issues. Do not fix files - only report them.

### Step 5: Review Checklist

#### Code Quality

- SQL injection risks — use `pg_query_params()` instead of string concatenation
- Input validation and sanitization
- Session/authorization checks in `inc_*.php`
- Error handling — no bare `@` suppression without justification
- Japanese character encoding handling (UTF-8)

#### Security

- Hardcoded credentials or API keys
- XSS vulnerabilities in jQuery DOM manipulation
- CSRF token inclusion in POST requests
- Proper use of `config` table for system settings

#### Database

- Parameterized queries
- Transaction wrapping (BEGIN/COMMIT/ROLLBACK)
- No N+1 query patterns in loops
- Index usage on WHERE/JOIN columns

#### Frontend

- AJAX error handling with `.fail()` callbacks
- Event handlers properly bound for dynamic content

#### Branch-Specific

- New files follow naming conventions (`inc_*.php`, `cls*.php`)
- No changes to `vendor/`, `node_modules/`, `ssl/kanri/vendor/`
- Migration SQL included if schema changed
- Tests added/updated for new features

### Step 6: Output Report

**Single diff mode:** Output all findings, then final summary (PASS/FAIL).

**File-based mode:** Report findings per file, then final consolidated summary (PASS/FAIL).

Use the issue format defined in the agent for all findings.
