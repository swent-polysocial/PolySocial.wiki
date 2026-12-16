<!-- Contributors: Claude -->
<!-- Contributors: Claude (Opus 5.5, Anthropic) (the agents credited and the pipeline for harder tasks, M3); Konstantinos Perdikeas (directed, reviewed and owns it). -->

How the team develops PolySocial with AI coding agents. The rules live in the repository, where they are reviewed in PRs like code; this page summarizes them and links to them. The contributor headers in the repository credit three agents so far: Claude, OpenAI Codex and, for a few files, Google's Gemini.

## The agent files

| File | What it is for |
|---|---|
| [`AGENTS.md`](https://github.com/swent-polysocial/PolySocial/blob/main/AGENTS.md) | The rules every agent follows: the fixed project decisions, the course rules, the architecture boundaries (MVVM, data and device access behind interfaces, handled failures), the Security Rules process, the build and test commands, the definition of done and the agent workflow. |
| [`CONTEXT.md`](https://github.com/swent-polysocial/PolySocial/blob/main/CONTEXT.md) | The session context: the current state of the code and tooling, the decided design (which wins over older issue text), known traps, open questions and a one-line decision log. Agents read it at the start of every session. |
| [`MODULARITY.md`](https://github.com/swent-polysocial/PolySocial/blob/main/MODULARITY.md) | How to reuse code correctly: search the current code before writing, reuse only what means the same thing and is current on `main`, adapt it and check every caller, and never drop correct code to make a change smaller. |
| [`.github/skills/code-review/SKILL.md`](https://github.com/swent-polysocial/PolySocial/blob/main/.github/skills/code-review/SKILL.md) | The code-review skill: a checklist for reviewing a PR or a local diff against `AGENTS.md` and the [Team Agreement](Team-Agreement), with comments marked `Important`, `Question` or `Nitpick`. It never approves, requests changes or merges. |
| [`.github/pull_request_template.md`](https://github.com/swent-polysocial/PolySocial/blob/main/.github/pull_request_template.md) | The PR description every PR fills in, including the Reuse note and the review checklist. |

Before changing anything, an agent also reads the [README](https://github.com/swent-polysocial/PolySocial#readme) (the app and a short setup), [`docs/Operations.md`](https://github.com/swent-polysocial/PolySocial/blob/main/docs/Operations.md) (full setup, tests, deploys), the issue, this wiki (in particular the [Team Agreement](Team-Agreement), where the team's process decisions live), `MODULARITY.md` and the code near the change. `CONTEXT.md` points to the [Architecture Diagram](Architecture-Diagram) for the design.

## The workflow

[`AGENTS.md`, "Agent workflow"](https://github.com/swent-polysocial/PolySocial/blob/main/AGENTS.md#agent-workflow) sets the steps for every task:

1. **Context and secrets check.** Read `CONTEXT.md`, check that nothing private was ever committed, restate the issue's goal and acceptance criteria, and read the relevant code and its tests.
2. **Search and reuse, then implement with tests.** Look for what the change can reuse or adapt (`MODULARITY.md`, sections 1 to 3), then make one reviewable change that follows the architecture, with its tests, failure paths included, in the same change.
3. **Format and run the checks.** `ktfmtFormat`, then the build, lint, unit and instrumented tests, and the rules tests when the Security Rules change. Fix the causes of failures.
4. **Definition of done.** Review the full diff for stray files, secrets, missing contributor comments, error handling, real assertions and duplicated or wrongly reused code, and update `CONTEXT.md` if the change made an important decision ([definition of done](https://github.com/swent-polysocial/PolySocial/blob/main/AGENTS.md#definition-of-done)).
5. **Pull request.** Open or update the PR with the required description. Review, approval and the merge stay with the team.

When the issue, the rules or a teammate leave something unclear, the agent stops and asks, with the options it sees and its recommendation, instead of guessing ([When blocked or unsure](https://github.com/swent-polysocial/PolySocial/blob/main/AGENTS.md#when-blocked-or-unsure)).

## The pipeline for harder tasks

For a task that is hard to get right (rules, concurrency, several features at once), the author runs a longer pipeline on top of the workflow above. It was used for the event album and adding photos, for example (#426, #388):

1. **Tests first.** The agent writes the failing tests from the acceptance criteria and the edge cases (expiry, races, offline, a modified client) before the code. The author approves the plan before any code is written.
2. **Mutation-checked tests.** For each behavior, the agent breaks the code on purpose (removes a check, swaps a condition) and confirms a test fails, then restores it. A test that still passes is fixed or replaced, so every test catches a real bug.
3. **A fresh testing agent.** A new agent session, with none of the author's context, reads the change and its tests and looks for missing cases and weak assertions.
4. **A fresh reviewer agent.** Another new session reviews the full diff with the [code-review skill](https://github.com/swent-polysocial/PolySocial/blob/main/.github/skills/code-review/SKILL.md), as a teammate would.
5. **The teammate's review.** The PR then goes through the normal human review. The agents' reviews never replace it.

Simple tasks skip steps 3 and 4. CI runs the full checks anyway, so slow local runs that CI repeats are skipped there too.

## What agents never do

From [`AGENTS.md`, "Never do"](https://github.com/swent-polysocial/PolySocial/blob/main/AGENTS.md#never-do) and the sections it refers to, an agent never:

- merges, approves or dismisses a review on its own PR: the human author merges;
- pushes or force-pushes `main`, or force-pushes a branch others also push to;
- deploys Security Rules, indexes or Cloud Functions: a person deploys from an up-to-date `main` after the merge;
- loosens a Security Rule to make a feature or a test work, or changes the rules without the [rules process](https://github.com/swent-polysocial/PolySocial/blob/main/AGENTS.md#firestore-security-rules) (allowed and denied rules tests, local emulator results, a reviewer's sign-off);
- edits `.github/workflows/`, the authentication logic or the repository settings without team approval;
- commits secrets, service-account files or the Sonar token;
- skips or weakens tests, or disables CI steps or lint rules to get green;
- claims a check passed without running it.

## Acknowledging, reviewing and owning AI work

- **Acknowledged in the files.** Every file that AI contributed to has a contributor comment at the top naming the contributor and what it did; for a format that allows no comment, the PR and another tracked file say it instead. Commits keep the human authors' own Git identities, with no AI `Co-authored-by` trailer or AI signature. `AGENTS.md` and `CONTEXT.md` change in almost every PR, so they keep a fixed header saying they were written with AI assistance, and each PR says what AI contributed to them ([Acknowledging AI and other sources](https://github.com/swent-polysocial/PolySocial/blob/main/AGENTS.md#acknowledging-ai-and-other-sources)).
- **Reviewed like any change.** AI work takes the same path as any other change: a branch of its human author, a PR with the full description, at least one teammate's substantive review and the same CI and SonarCloud quality gate. An AI review can help, but it never replaces a teammate's approval.
- **Owned by its human author.** The team owns every change. The author reads and understands everything they submit, and can explain its design, behavior, tests and review comments to the coaches.

## Keeping the documents current

- A PR that makes or changes an important decision (architecture, data model, Security Rules, dependencies, setup or process), finds a non-obvious trap or settles an open question updates `CONTEXT.md` in the same PR ([Session context](https://github.com/swent-polysocial/PolySocial/blob/main/AGENTS.md#session-context-contextmd)).
- If `CONTEXT.md` disagrees with the code, an issue or a teammate, the agent flags it and asks. For process, `AGENTS.md` and the [Team Agreement](Team-Agreement) win over `CONTEXT.md`, and where those two disagree, the Team Agreement wins and `AGENTS.md` is updated to match.
- Changes to `AGENTS.md`, `CONTEXT.md` and `MODULARITY.md` go through a branch and a reviewed PR; a documentation-only change needs no issue.
- The wiki has no PRs, so its text comes from reviewed sources: the [Architecture Diagram](Architecture-Diagram) is copied from `docs/Architecture-Diagram.md` on `main`, and this page links the repository's files instead of restating them.
