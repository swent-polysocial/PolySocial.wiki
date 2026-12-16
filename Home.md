<!-- Contributors: Mehdi (@mehdifddl), with OpenAI Codex assistance (M1 delivery links and verification, #138). -->
<!-- Contributors: Franciszek Najda, with Claude (Opus 5.5, Anthropic) assistance (M2 delivery links, #355). -->
<!-- Contributors: OpenAI Codex (final M2 branch, CI and release links, APK installation, Steve status and live M2 Figma link, #355). -->
<!-- Contributors: Claude (Opus 5.5, Anthropic) (the M3 delivery links, release and checks); Konstantinos Perdikeas (directed, checked and owns them). -->

Welcome to the PolySocial wiki!

## [Team Agreement](Team-Agreement)

How the team works. This is a living document: update the relevant page whenever the team changes a rule.

1. [Code Review & PR Standards](Code-Review-and-PR-Standards): review checklist, approval rule, author's role
2. [Git Conventions](Git-Conventions): branch protection, branch naming, commit messages, merge conflicts
3. [Scrum Ceremonies](Scrum-Ceremonies): meetings, Definition of Ready, Definition of Done
4. [Time Budget & Availability](Time-Budget-and-Availability): weekly commitment, absences, communication
5. [Tooling](Tooling): where things live, estimation
6. [Roles & Rotation](Roles-and-Rotation): Scrum Master and Product Owner responsibilities, rotation plan

## [Agentic Workflow](Agentic-Workflow)

- [Agentic Workflow](Agentic-Workflow): how the team develops with AI coding agents: the agent files, the workflow, what agents never do, and how AI work is acknowledged, reviewed and owned

## [Architecture](Architecture-Diagram)

- [Architecture Diagram](Architecture-Diagram): layers, navigation, feature slices, data model, Security Rules and design decisions

The repository's deep-dive docs explain the hard parts in more detail:

- [App behavior](https://github.com/swent-polysocial/PolySocial/blob/main/docs/App-behavior.md): the privacy notice, the one-off location on the Map, and startup routing with email verification
- [Groups, chat and account deletion](https://github.com/swent-polysocial/PolySocial/blob/main/docs/Group-Chat-Deletion.md): what deleting an account, cancelling an event or emptying a group does to groups and chat messages, what is kept, and the deploy order
- [Association review](https://github.com/swent-polysocial/PolySocial/blob/main/docs/Association-Review.md): how a PolySocial admin verifies, declines or revokes an association in the Firebase console, and what each account can access
- [Student UX test](https://github.com/swent-polysocial/PolySocial/blob/main/docs/Student-UX-Test.md): the test protocol and the feedback of five students outside the team (also on this wiki as [Student UX protocol and feedback](Student-UX-Test))
- [Privacy screen assets](https://github.com/swent-polysocial/PolySocial/blob/main/docs/Privacy-assets.md): the Figma assets the Privacy & data screen uses, and how they are credited
- [Traps in `CONTEXT.md`](https://github.com/swent-polysocial/PolySocial/blob/main/CONTEXT.md#traps): non-obvious pitfalls in the Security Rules, sessions, Compose, tests, CI and the map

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

Delivery deadline **13 November 2026, 08:45 Europe/Zurich**. [Delivery checklist and evidence](https://github.com/swent-polysocial/PolySocial/issues/355).

| Deliverable | Link and status on 13 November |
|---|---|
| Figma | [**Latest M2 design**](https://www.figma.com/design/7Gt7tmy1ikpNyNBh1P6QdY/App-Mockup?node-id=123-467) opens the live M2 page in App Mockup. The [saved M2 version](https://www.figma.com/design/7Gt7tmy1ikpNyNBh1P6QdY/App-Mockup?version-id=2420714461856722284&node-id=130-657) records the delivery snapshot. |
| Architecture | The [Architecture Diagram](Architecture-Diagram) mirrors the [source at the M2 delivery commit](https://github.com/swent-polysocial/PolySocial/blob/0156035474f2ff8f85af388dd1b24d2e81bf194a/docs/Architecture-Diagram.md). |
| Product and Sprint 6 backlogs | The [Scrum Board](https://github.com/orgs/swent-polysocial/projects/1) contains the Product Backlog and the **Sprint 6** backlog (iteration starting 13 November, Sprint 6 PO Mohamed). All 30 Sprint 6 tasks have an assignee, epic, priority and estimate. Access requires GitHub project permissions. |
| Code and CI | [Successful main run 43350720589](https://github.com/swent-polysocial/PolySocial/actions/runs/43350720589) for commit [`0156035`](https://github.com/swent-polysocial/PolySocial/commit/0156035474f2ff8f85af388dd1b24d2e81bf194a). Checks, builds, unit tests, both instrumented-test shards and SonarCloud analysis passed. |
| Coverage and end-to-end tests | [SonarCloud](https://sonarcloud.io/project/overview?id=swent-polysocial_PolySocial) reported a passing quality gate, **99.4% line coverage** and 96.1% overall coverage at the delivery commit. CI runs the [student flow (#199)](https://github.com/swent-polysocial/PolySocial/pull/199) and the [organizer flow (#268)](https://github.com/swent-polysocial/PolySocial/pull/268). |
| APK | [**Download polysocial-M2-debug.apk**](https://github.com/swent-polysocial/PolySocial/releases/download/M2/polysocial-M2-debug.apk) from the [Milestone 2 release](https://github.com/swent-polysocial/PolySocial/releases/tag/M2). Open the APK directly on Android 9 or newer. This is the verified [CI artifact](https://github.com/swent-polysocial/PolySocial/actions/runs/43350720589/artifacts/14005297493), signed with the team's shared CI key. If M1 or another build signed with a different key is installed, uninstall it once before installing M2. Uninstalling removes local app data. Future builds signed with the shared key can install as updates. |
| Technical requirements | Firebase provides Authentication, Cloud Firestore and Cloud Functions. The app uses GPS for distances on the Map and in the Events distance filter. Students can sign in with EPFL email or Google, and associations sign in with email. |
| M2 snapshot | The [M2 branch](https://github.com/swent-polysocial/PolySocial/tree/refs/heads/M2) and [M2 tag and release](https://github.com/swent-polysocial/PolySocial/releases/tag/M2) both point to the commit used to build the APK. |
| Scrum process documents | Sprint 3, 4 and 5 stand-ups, team retrospectives and individual retrospectives were submitted in Steve. |
| User experience | The [student UX report](Student-UX-Test) records feedback from five students outside the team on the previous sprint's build. |

## Milestone M3

Delivery deadline **11 December 2026, 08:45 Europe/Zurich**.

| Deliverable | Link and status on 11 December |
|---|---|
| Figma | [App Mockup, page **M3**](https://www.figma.com/design/7Gt7tmy1ikpNyNBh1P6QdY/App-Mockup?node-id=1930-1634), linked from the README and [Tooling](Tooling). |
| Architecture | The [Architecture Diagram](Architecture-Diagram) mirrors [`docs/Architecture-Diagram.md`](https://github.com/swent-polysocial/PolySocial/blob/main/docs/Architecture-Diagram.md) on `main`, and its overview image is in the [README](https://github.com/swent-polysocial/PolySocial#architecture). |
| Documentation | The [README](https://github.com/swent-polysocial/PolySocial#readme) says what the app does, how to install it and how it's built, with a short setup; [`docs/Operations.md`](https://github.com/swent-polysocial/PolySocial/blob/main/docs/Operations.md) has the full setup, testing, deploys and the other runbooks. [`AGENTS.md`](https://github.com/swent-polysocial/PolySocial/blob/main/AGENTS.md) sets the coding standards, the architecture rules, the build and test commands and the agent workflow. [`CONTEXT.md`](https://github.com/swent-polysocial/PolySocial/blob/main/CONTEXT.md) holds the decisions in force and the traps, [`MODULARITY.md`](https://github.com/swent-polysocial/PolySocial/blob/main/MODULARITY.md) explains how to reuse code, and the [Agentic Workflow](Agentic-Workflow) page shows how these files fit together. The deep dives are listed under [Architecture](#architecture) above. |
| Code and CI | [Successful main run 48685913839](https://github.com/swent-polysocial/PolySocial/actions/runs/48685913839) for commit [`c5cb365`](https://github.com/swent-polysocial/PolySocial/commit/c5cb365e37e7b6c01c7360d67c5ee22cbc280136). Checks, rules tests, builds, unit tests, both instrumented-test shards (inside the Firebase emulators) and SonarCloud analysis passed. |
| Coverage and quality | [SonarCloud](https://sonarcloud.io/project/overview?id=swent-polysocial_PolySocial) at that commit: quality gate passed, **0 open issues**, 0 security hotspots to review, 0% duplication, **99.3% line coverage**, 88.8% branch coverage and 95.7% overall coverage. |
| End-to-end tests | Six in [`androidTest/.../endtoend`](https://github.com/swent-polysocial/PolySocial/tree/main/app/src/androidTest/java/com/polysocial/endtoend), all run by CI, covering both epics: the student flow (#136), an organizer managing an event (#239), finding a group and chatting (#380), a friend chat (#434), registered events offline (#379) and checking in to open the event album (#426). An integration test also runs registration, check-in and the album through the real repositories and Security Rules on the emulators ([#655](https://github.com/swent-polysocial/PolySocial/pull/655)). |
| APK | [**Download polysocial-M3-debug.apk**](https://github.com/swent-polysocial/PolySocial/releases/download/M3/polysocial-M3-debug.apk) from the [Milestone 3 release](https://github.com/swent-polysocial/PolySocial/releases/tag/M3). It is the CI artifact of the run above, signed with the team's shared CI key, so it installs as an update over M2. Android 9 or newer. |
| Technical requirements | Firebase Authentication (EPFL email or EPFL Google account for students, any email for associations), Cloud Firestore, Cloud Storage (album and profile photos) and Cloud Functions. Sensors: the camera (scanning QR codes to add friends and to check in) and GPS (one-off reads for distances and the location check-in). Offline: Firestore's cache keeps loaded events, registered events, their schedule and reminders available. |
| M3 snapshot | The [M3 branch](https://github.com/swent-polysocial/PolySocial/tree/refs/heads/M3) and [M3 tag and release](https://github.com/swent-polysocial/PolySocial/releases/tag/M3) both point to the commit used to build the APK. |

## [Planning](Risk-Planning-and-API-Evaluation)

- [Risk Planning & API Evaluation](Risk-Planning-and-API-Evaluation): API evaluation matrix, key technical risks and mitigations
