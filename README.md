# Code Review Agent for Care-wing (SCW)

An AI-powered code review agent built with [opencode](https://opencode.ai) for the Care-wing (SCW) long-term care management system.

## Overview

This agent provides automated code reviews for the SCW codebase, focusing on:

- Bug detection and logic errors
- Security vulnerabilities (SQL injection, XSS, CSRF)
- Code quality and consistency
- Formatting compliance (PSR-12 for PHP, Prettier for JS/HTML/CSS)

## Project Structure

```
code-review-agent/
├── .opencode/
│   ├── agents/
│   │   └── code-review.md      # Agent definition and behavior
│   ├── skills/
│   │   └── code-review/
│   │       └── SKILL.md        # Review checklist and rules
│   └── package.json
├── AGENTS.md                   # SCW project documentation
├── opencode.json               # opencode configuration
└── README.md
```

## Features

### Code Review Agent

The agent (`code-review.md`) performs reviews by:

1. Loading the `code-review` skill for project-specific rules
2. Analyzing git diffs for bugs, security issues, and code quality
3. Checking formatting with `php-cs-fixer` (PHP) and `prettier` (JS/HTML/CSS)
4. Structured output with severity levels and fix suggestions

### Review Checklist

**PHP (Backend)**

- SQL injection prevention (`pg_query_params()`)
- Input validation and sanitization
- Session/authorization checks
- Japanese character encoding (UTF-8)

**JavaScript (Frontend)**

- XSS in jQuery DOM manipulation
- AJAX error handling
- CSRF token inclusion

**Database**

- Parameterized queries
- Transaction usage for INSERT/UPDATE/DELETE
- N+1 query detection

## Usage

### Running a Review

The agent is configured as a subagent with read-only permissions. To use it:

1. Ensure opencode is installed
2. Run a code review through opencode's agent system
3. The agent will analyze staged/unstaged changes and output issues

### Formatting Checks

**PHP files:**

```bash
php php-cs-fixer fix --using-cache=no --rules=@PSR12 --dry-run <file>
```

**JS/HTML/CSS files:**

```bash
npx prettier --check <file>
```

## Configuration

### opencode.json

Configures formatters for the project:

- **prettier**: JS, HTML, CSS, JSON, MD files
- **phpfmt**: PHP files using php-cs-fixer with PSR-12 rules

### Agent Permissions

The code-review agent has restricted permissions:

- **Edit**: Denied (review-only)
- **Bash**: Limited to git commands and formatting checks
- **Skill**: Can load the code-review skill

## Target Project

This agent is designed for the [Care-wing (SCW)](https://github.com/anomalyco/opencode) system:

- PHP 8.3 backend (procedural style)
- PostgreSQL 14 database
- jQuery frontend
- Japanese localization (UTF-8)

See [AGENTS.md](./AGENTS.md) for complete SCW project documentation.

## License

MIT
