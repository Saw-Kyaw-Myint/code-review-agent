---
description: Format only git-changed files using prettier and phpfmt
subtask: true
---

Format only the files that have been changed in the current git working tree.

## Steps

1. Get the list of changed files:

   ```bash
   git diff --name-only
   git diff --cached --name-only
   git ls-files --others --exclude-standard
   ```

2. For each changed file, run the appropriate formatter:

   **JavaScript/HTML/CSS files** (.js, .html, .css, .json, .md):

   ```bash
   npx prettier --write <file>
   ```

   **PHP files** (.php):

   ```bash
   php php-cs-fixer fix --using-cache=no --rules=@PSR12 <file>
   ```

3. After formatting, run `git diff` to show what formatting changes were made.

4. Summarize which files were formatted and any issues encountered.

## Important

- Only format files that are tracked by git or newly added
- Skip vendor/ directories and node_modules/
- If a formatter is not installed, report it and skip that file type
