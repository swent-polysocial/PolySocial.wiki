## Branch protection
- `main` is protected: no direct pushes, PR + approval + green CI required.
- PRs are merged with **rebase merge** to keep `main` history linear while preserving each PR's individual commits (the course assesses our Git history), so every commit should be small and meaningful on its own.

## Branch naming
All branches reference the issue they close:

| Type | Pattern | Example |
|---|---|---|
| Feature | `feature/<issue-number>-<short-description>` | `feature/42-event-map` |
| Fix | `fix/<issue-number>-<short-description>` | `fix/57-login-crash` |
| Refactor | `refactor/<issue-number>-<short-description>` | `refactor/61-repo-layer` |
| Tests | `test/<issue-number>-<short-description>` | `test/63-matching-tests` |
| Chore / CI / docs | `chore/<issue-number>-<short-description>` | `chore/12-ci-cache` |

**Exception: documentation-only changes** (Markdown docs such as `AGENTS.md` or the README, with no change to code, build files, configuration, workflows, or Security Rules) do not need an issue. Name the branch `chore/<short-description>` (for example `chore/update-agents-md`) and write "No linked issue (docs-only)" in the PR description. They still need a PR and a teammate's approval.

## Commit messages
We follow [Conventional Commits](https://www.conventionalcommits.org/): `feat: …`, `fix: …`, `test: …`, `refactor: …`, `chore: …`, `docs: …`.

## Merge conflicts
1. If a branch conflicts with `main`, the author **rebases onto `main`** locally and resolves the conflicts.
2. If the resolution changes logic written by someone else, the author pings that person for a quick check.
3. Force-pushing is allowed **only on your own feature branch**, using `git push --force-with-lease`. Never force-push `main`.
