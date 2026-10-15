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
| Figma | [App Mockup, named version **M1**](https://www.figma.com/design/7Gt7tmy1ikpNyNBh1P6QdY/App-Mockup?version-id=2410718999360391777&node-id=123-467) (version-history snapshot for the milestone). The [live file](https://www.figma.com/design/7Gt7tmy1ikpNyNBh1P6QdY/App-Mockup?node-id=123-467) is publicly viewable. |
| Architecture | [Architecture Diagram](Architecture-Diagram). Markdown, SVG and PNG match the repository's `main`; Sprint 2 update [#170](https://github.com/swent-polysocial/PolySocial/pull/170) is merged and [#139](https://github.com/swent-polysocial/PolySocial/issues/139) is closed. |
| Product and Sprint 3 backlogs | [Scrum Board](https://github.com/orgs/swent-polysocial/projects/1). Final contents require confirmation by the human owners. |
| Code and CI | [Repository](https://github.com/swent-polysocial/PolySocial); [successful main run 38811663182](https://github.com/swent-polysocial/PolySocial/actions/runs/38811663182), commit `57e797751c06ef53d051bdeef9e8c64c60f584e0`. Builds, unit tests, both instrumented-test shards and Sonar analysis passed. This is a verified baseline, not the final M1 APK run. |
| Coverage and end-to-end test | [SonarCloud main](https://sonarcloud.io/project/overview?id=swent-polysocial_PolySocial): quality gate OK; 99.6% line coverage and 89.2% branch coverage when checked. [M1 end-to-end test #199](https://github.com/swent-polysocial/PolySocial/pull/199) is merged and included in the successful baseline. |
| APK | Final artifact-bearing main run pending [#176](https://github.com/swent-polysocial/PolySocial/pull/176) / [#137](https://github.com/swent-polysocial/PolySocial/issues/137). The successful baseline above has no APK artifact. Phone installation/startup remains unverified. |
| Release branch | **M1** is pending the final successful main run containing `polysocial-apk`; it must point to that run's exact commit. |
| Scrum process documents | Sprint 2 stand-up, team retrospective and individual retrospectives in Steve require confirmation by their human owners. |

The APK run and release branch must replace the pending entries before #138 can be closed. Project tools and the outstanding team-chat link are recorded on [Tooling](Tooling).

## [Planning](Risk-Planning-and-API-Evaluation)

- [Risk Planning & API Evaluation](Risk-Planning-and-API-Evaluation): API evaluation matrix, key technical risks and mitigations
