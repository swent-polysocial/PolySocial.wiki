<!-- Contributors: Mehdi (@mehdifddl), with OpenAI Codex assistance (M1 delivery links and verification, #138). -->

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

## [Planning](Risk-Planning-and-API-Evaluation)

- [Risk Planning & API Evaluation](Risk-Planning-and-API-Evaluation): API evaluation matrix, key technical risks and mitigations
