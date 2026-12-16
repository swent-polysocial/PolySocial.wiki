<!-- Contributors: Claude (Opus 5.5, Anthropic) (the deploy line in Author's role, #310). -->
## Review checklist
Every PR must satisfy **all** of the following before it can be merged:

- **CI is green**: build, lint and all tests pass.
- **Tests with real assertions**: new logic comes with tests that actually assert behaviour (no empty or assertion-free tests).
- **Coverage**: at least **95% line coverage** and **65% branch coverage** on new code, as reported by JaCoCo/SonarCloud in CI. Overall project coverage must not decrease.
- **Tests ship with the code**: tests (including fakes and test helpers) are in the same PR as the code they test, possibly in separate commits. A bug fix and its regression test go in the same commit.
- **Bounded diff**: at most **~1000 changed lines of production code** (`app/src/main` and build files). Tests, fakes, fixtures, resources and generated files don't count, so tests are never trimmed to fit the cap; reviewers still read them in full. Larger work is split into several PRs, and even under the cap a PR that does two things is split along a natural seam.
- **Error handling**: failures (network, Firestore, permissions, invalid input) are handled and surfaced in the UI state, not swallowed.
- **MVVM respected**: no business logic or data access in composables; UI talks to ViewModels, ViewModels talk to repositories.
- **Author attribution**: the PR has an assignee, and commits written with someone else include a `Co-authored-by:` trailer.
- **No live network calls in tests** (see Risk 3 in [Risk Planning & API Evaluation](Risk-Planning-and-API-Evaluation)).

## Approval rule
- At least **1 peer approval** is required before merging to `main`.
- If new commits are pushed after approval, the reviewer must **re-approve**.

## Author's role
- The author never merges their own PR without explicit approval from the reviewer.
- The author responds to review comments within **24h** on working days.
- After merging a PR that changes the Security Rules, the Firestore indexes or the Cloud Functions, the author deploys it from an up-to-date `main`, or asks a teammate to. Any team member can deploy; see [Deploying to Firebase](https://github.com/swent-polysocial/PolySocial/blob/main/docs/Operations.md#deploying-to-firebase) in `docs/Operations.md`.
