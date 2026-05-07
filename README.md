# gh-cherry-check

A GitHub CLI extension to detect missing cherry-picks between branches,
and compare actual file differences.

## Installation

```bash
gh extension install jnyo/gh-cherry-check
```

## Usage

```bash
# Check for missing cherry-picks (default)
gh cherry-check production main

# Show file diff between branches
gh cherry-check production main --diff

# Show only affected file names
gh cherry-check production main --diff --name-only

# Show diff statistics
gh cherry-check production main --diff --stat

# Ignore whitespace
gh cherry-check production main --diff -w
```

## Why `..` instead of `...`?

GitHub PRs use `...` (three-dot) diff by default, which compares from the common ancestor.

This extension uses `..` (two-dot) for `--diff`, which compares actual file contents directly — useful when the same change was applied via cherry-pick and has a different commit hash.
