---
name: code-review
description: Instructions for performing thorough code reviews on PHP, JavaScript, and Python codebases
license: MIT
compatibility: opencode
metadata:
  audience: developers
  workflow: review
---

## What I do

Provide structured code review instructions for the Care-wing (SCW) project.

## When to use me

Use this skill when reviewing code changes in the SCW codebase. Load this skill before starting a review to get context-specific review guidelines.

## Workflow Rules

- Review based on the diff only — do NOT read full files for context
- Output issues only; skip sections with no issues
- Keep each issue to 1-2 lines (severity, file, problem, fix)

## Review Checklist

### PHP Code (Backend)

- Check for SQL injection risks - ensure `pg_query_params()` is used instead of string concatenation
- Verify proper input validation and sanitization
- Ensure session/authorization checks exist in controller files (`inc_*.php`)
- Check error handling - avoid `@` suppression without justification
- Verify Japanese character encoding handling (UTF-8)

### JavaScript Code (Frontend)

- Check for XSS vulnerabilities in jQuery DOM manipulation
- Verify AJAX error handling with `.fail()` callbacks
- Check for proper CSRF token inclusion in POST requests
- Ensure event handlers are properly bound (especially for dynamic content)

### Database Queries

- Verify parameterized queries are used
- Check for proper index usage on WHERE/JOIN columns
- Look for N+1 query patterns in loops
- Ensure every database process (INSERT, UPDATE, DELETE) uses a transaction (`pg_query($conn, "BEGIN")` ... `pg_query($conn, "COMMIT")` / `pg_query($conn, "ROLLBACK")`)
- Flag any bare INSERT/UPDATE/DELETE outside a transaction block as a critical finding

### Formatting

**PHP files** — Run `php php-cs-fixer fix --using-cache=no --rules=@PSR12 <file>` on changed `.php` files. Report if code does not follow PSR-12 style.

**JS/HTML/CSS files** — Run `npx prettier --write <file>` on changed `.js`, `.html`, `.css`, `.json` files. Report if code is not properly formatted.

**Embedded CSS/JS in PHP files** — Check inline `<style>` and `<script>` blocks against surrounding code conventions. Flag inconsistent spacing (e.g., spaces after colons in CSS), indentation, or brace style.

**PHP control structures** — Use `else if` instead of `elseif` to match the codebase convention.

**Git changes only** — Only review/format files returned by:

```bash
git diff --name-only
git diff --cached --name-only
git ls-files --others --exclude-standard
```

Skip `vendor/`, `node_modules/`, and `ssl/kanri/vendor/` directories.

### General

- Follow existing file naming conventions (`inc_*.php`, `cls*.php`)
- Check for hardcoded credentials or API keys
- Verify proper use of the `config` table for system settings
- Ensure new features respect the multi-tenant architecture
