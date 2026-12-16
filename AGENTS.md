# Agent instructions for prevolve-watcher

## Before working

Follow the repository guidance below. If two rule files conflict, pause and ask the maintainer before acting on the conflict.

This repository is public. Read `README.md` for Watch2Print behavior and filename conventions. Preserve the wait for complete file sync and test routing with synthetic filenames and mocked queues. Keep private configuration and production identifiers out of public changes.

## GitHub workflow for Codex

1. Check the working tree, remote branches and open PRs for overlapping work. Never modify or rebase someone else's branch or include their uncommitted files.
2. Before the first edit, run `git fetch origin`. Fast-forward a clean, behind base with `git merge --ff-only origin/main` while on `main`, or start from the freshly fetched `origin/main` in an isolated checkout. Stop and report divergence.
3. Use a new `codex/<short-topic>` branch and open a PR against `main`. Never commit or push directly to the default branch. For Shopify theme work, never push to live main or write theme files directly to Shopify. Wait for maintainer approval of a preview.
4. Review the diff and run relevant checks. Never commit secrets, tokens, `.env` files, customer data or large binaries. Keep customer build files in Dropbox.
5. Commit and push task work in the same session. Push unfinished work to your branch with a draft PR. Report any blocker explicitly. Never assume another agent can see unpublished local work.

End every PR description with this section, filling in all four items.

```markdown
## Handoff
- Changed: ...
- Tested: ...
- Unfinished: ...
- First next step for Claude or Codex: ...
```

## Working with the maintainer

- Work in the background. Avoid interactive browser or desktop control, clipboard use and visible windows unless explicitly authorized for that step.
- Avoid em dashes in new writing. Use Windows PowerShell 5.1 for commands the user will run. Avoid Bash syntax and shell chaining with double ampersands or double pipes.
