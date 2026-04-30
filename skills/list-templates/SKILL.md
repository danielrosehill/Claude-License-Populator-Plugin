---
name: list-templates
description: List all license templates in the user's configured template store, with a one-line summary of each. Use when the user says "what license templates do I have?", "list my licenses", or before populating/recommending so the user can see what's available.
---

# List Templates

Enumerate the user's template store and display a compact table.

## Steps

1. Read the plugin config:
   ```
   ${CLAUDE_USER_DATA:-${XDG_DATA_HOME:-$HOME/.local/share}/claude-plugins}/license-populator/config.json
   ```
   If missing, invoke `setup-template-store` first.
2. List files in `template_store_path` (non-recursive, exclude `README.md` and dotfiles).
3. For each file, parse YAML frontmatter (if present) for `name`, `summary`, `permissions`, `conditions`, `limitations`. If no frontmatter, derive a name from the filename and skip the metadata.
4. Render a table:

   | File | Name | Summary | Permissions | Conditions | Limitations |
   |------|------|---------|-------------|------------|-------------|

5. End with the resolved store path so the user can browse the directory directly.

## Notes

- Read-only. Do not modify templates.
- If the store is empty, suggest running `setup-template-store` with seeding enabled.
