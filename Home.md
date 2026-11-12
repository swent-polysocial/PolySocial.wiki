<!-- Contributors: Mehdi (@mehdifddl), with OpenAI Codex assistance (M1 delivery links and verification, #138). -->
<!-- Contributors: Franciszek Najda, with Claude (Opus 5.5, Anthropic) assistance (M2 delivery links, #355). -->

Welcome to the PolySocial wiki!

## [Team Agreement](Team-Agreement)

How the team works. This is a living document: update the relevant page whenever the team changes a rule.

1. [Code Review & PR Standards](Code-Review-and-PR-Standards): review checklist, approval rule, author's role
2. [Git Conventions](Git-Conventions): branch protection, branch naming, commit messages, merge conflicts
3. [Scrum Ceremonies](Scrum-Ceremonies): meetings, Definition of Ready, Definition of Done
4. [Time Budget & Availability](Time-Budget-and-Availability): weekly commitment, absences, communication
5. [Tooling](Tooling): where things live, estimation
6. [Roles & Rotation](Roles-and-Rotation): Scrum Master and Product Owner responsibilities, rotation plan

## [Architecture](Architecture-Diagram)

- [Architecture Diagram](Architecture-Diagram): layers, navigation, feature slices, data model, Security Rules and design decisions

## Milestone M1

Delivery deadline: **16 October 2026, 08:45 Europe/Zurich**. [Delivery checklist and evidence: #138](https://github.com/swent-polysocial/PolySocial/issues/138).

| Deliverable | Link and verified status on 16 October |
|---|---|
| Figma | [App Mockup, named version **M1**](https://www.figma.com/design/7Gt7tmy1ikpNyNBh1P6QdY/App-Mockup?version-id=2410718999360391777&node-id=123-467) (version-history snapshot for the milestone). The [live file, page **M2**](https://www.figma.com/design/7Gt7tmy1ikpNyNBh1P6QdY/App-Mockup?node-id=123-467) is publicly viewable and is the M2 design. |
| Architecture | [Architecture Diagram](Architecture-Diagram). Markdown, SVG and PNG match the repository's `main`; Sprint 2 update [#170](https://github.com/swent-polysocial/PolySocial/pull/170) is merged and [#139](https://github.com/swent-polysocial/PolySocial/issues/139) is closed. |
| Product and Sprint 3 backlogs | [Scrum Board](https://github.com/orgs/swent-polysocial/projects/1). Final contents require confirmation by the human owners. |
| Code and CI | [Repository](https://github.com/swent-polysocial/PolySocial); [successful main run 38818145817, attempt 2](https://github.com/swent-polysocial/PolySocial/actions/runs/38818145817/attempts/2), commit `2bf445fa4b5e85afd62e3ccf1b6f0ef3acdd8172`. Checks, builds, unit tests, both instrumented-test shards and Sonar analysis passed. This run publishes the M1 APK below. |
| Coverage and end-to-end test | [SonarCloud main](https://sonarcloud.io/project/overview?id=swent-polysocial_PolySocial): quality gate OK; 99.6% line coverage and 89.2% branch coverage when checked. [M1 end-to-end test #199](https://github.com/swent-polysocial/PolySocial/pull/199) is merged and included in the successful baseline. |
| APK | [Successful main workflow run, attempt 2](https://github.com/swent-polysocial/PolySocial/actions/runs/38818145817/attempts/2) → [**polysocial-apk** download](https://github.com/swent-polysocial/PolySocial/actions/runs/38818145817/artifacts/12013751371). Sign in to GitHub, extract `app-debug.apk` and install on Android 9 or newer; uninstall any older CI build first because its signing key may differ. Artifact expires **23 October 2026, 01:12 Europe/Zurich**. APK signature and public Mapbox token configuration verified; phone installation/startup/navigation and native map rendering remain unverified ([#137](https://github.com/swent-polysocial/PolySocial/issues/137)). |
| M1 snapshot | Commit [`2bf445f`](https://github.com/swent-polysocial/PolySocial/tree/2bf445fa4b5e85afd62e3ccf1b6f0ef3acdd8172): `main` at delivery, the same commit as the APK run above. |
| Scrum process documents | Sprint 2 stand-up, team retrospective and individual retrospectives in Steve require confirmation by their human owners. |

The APK run and the M1 snapshot commit are linked above. The remaining delivery checks still need completion before #138 can be closed. Project tools and the outstanding team-chat link are recorded on [Tooling](Tooling).

## Milestone M2

Delivery deadline: **13 November 2026, 08:45 Europe/Zurich**. [Delivery checklist and evidence: #355](https://github.com/swent-polysocial/PolySocial/issues/355). This section is being filled in: rows marked **pending** are completed by the deadline, once the last Sprint 5 PRs are merged.

| Deliverable | Link and status on 12 November |
|---|---|
| Figma | [App Mockup, version **M2**](https://www.figma.com/design/7Gt7tmy1ikpNyNBh1P6QdY/App-Mockup?version-id=2420714461856722284&node-id=130-657), saved in the file's version history for the milestone. The [live file, page **M2**](https://www.figma.com/design/7Gt7tmy1ikpNyNBh1P6QdY/App-Mockup?node-id=123-467) keeps evolving ahead of the code. |
| Architecture | [Architecture Diagram](Architecture-Diagram), mirrored from [`docs/Architecture-Diagram.md`](https://github.com/swent-polysocial/PolySocial/blob/main/docs/Architecture-Diagram.md) on `main` at commit `3e41e264` (12 November, after [#387](https://github.com/swent-polysocial/PolySocial/pull/387)). It shows what is built and what Sprint 6 builds next (friends, QR check-in, chats). |
| Product and Sprint 6 backlogs | [Scrum Board](https://github.com/orgs/swent-polysocial/projects/1): the Product Backlog, and the **Sprint 6** backlog (iteration starting 13 November, Sprint 6 PO: Mohamed): every task assigned, tagged with its epic and priority, and estimated. |
| Code and CI | [Repository](https://github.com/swent-polysocial/PolySocial); latest [successful main run 43115505590](https://github.com/swent-polysocial/PolySocial/actions/runs/43115505590), commit `feca42ad`: checks, builds, unit tests, both instrumented-test shards and Sonar analysis passed. **Pending:** the run at the M2 delivery commit. |
| Coverage and end-to-end tests | [SonarCloud main](https://sonarcloud.io/project/overview?id=swent-polysocial_PolySocial): quality gate OK; 99.4% line coverage (96.2% overall coverage) at `feca42ad`, checked on 12 November. Two end-to-end tests run in CI: the student flow ([#199](https://github.com/swent-polysocial/PolySocial/pull/199)) and the organizer flow ([#268](https://github.com/swent-polysocial/PolySocial/pull/268)). |
| APK | [**polysocial-apk** download](https://github.com/swent-polysocial/PolySocial/actions/runs/43115505590/artifacts/13898023682) from the run above (expires 18 November 2026). Sign in to GitHub, extract `app-debug.apk` and install it on Android 9 or newer; uninstall any older CI build first. Google sign-in doesn't work with the CI APK, whose signing key isn't registered in Firebase ([#137](https://github.com/swent-polysocial/PolySocial/issues/137)); sign in with an email account. **Pending:** the APK of the M2 delivery commit, also attached to the `M2` release (#340). |
| Technical requirements | Public cloud service: Firebase (Authentication, Cloud Firestore, Cloud Functions). Phone sensor: GPS (distances on the Map and the Events distance filter). Authentication: EPFL email and Google sign-in for students, email sign-in for associations. |
| M2 snapshot | **Pending:** the `M2` tag and release on the delivery commit (#340). |
| Scrum process documents | **Pending:** Sprint 3 and Sprint 4 stand-ups, team retrospectives and individual retrospectives in Steve, each confirmed by its owner. |

## [Planning](Risk-Planning-and-API-Evaluation)

- [Risk Planning & API Evaluation](Risk-Planning-and-API-Evaluation): API evaluation matrix, key technical risks and mitigations
