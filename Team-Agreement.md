<html><head></head><body><h1>Team Process Agreement</h1>
<blockquote>
<p>Living document: update it whenever the team changes a rule, and log the change in the <a href="#changelog">Changelog</a> at the bottom.</p>
</blockquote>
<h2>1. Code Review &amp; PR Standards</h2>
<h3>Review checklist</h3>
<p>Every PR must satisfy <strong>all</strong> of the following before it can be merged:</p>
<ul>
<li><strong>CI is green</strong>: build, lint and all tests pass.</li>
<li><strong>Tests with real assertions</strong>: new logic comes with tests that actually assert behaviour (no empty or assertion-free tests).</li>
<li><strong>Coverage</strong>: at least <strong>80% line coverage</strong> and <strong>65% branch coverage</strong> on new code, as reported by JaCoCo/SonarCloud in CI. Overall project coverage must not decrease.</li>
<li><strong>Bounded diff</strong>: at most <strong>~1000 changed lines</strong>, excluding generated files, resources and test fixtures. Larger work is split into several PRs.</li>
<li><strong>Error handling</strong>: failures (network, Firestore, permissions, invalid input) are handled and surfaced in the UI state, not swallowed.</li>
<li><strong>MVVM respected</strong>: no business logic or data access in composables; UI talks to ViewModels, ViewModels talk to repositories.</li>
<li><strong>Author attribution</strong>: the PR has an assignee, and commits written with someone else include a <code>Co-authored-by:</code> trailer.</li>
<li><strong>No live network calls in tests</strong> (see Risk 3).</li>
</ul>
<h3>Approval rule</h3>
<ul>
<li>At least <strong>1 peer approval</strong> is required before merging to <code>main</code>.</li>
<li>If new commits are pushed after approval, the reviewer must <strong>re-approve</strong>.</li>
</ul>
<h3>Author's role</h3>
<ul>
<li>The author never merges their own PR without explicit approval from the reviewer.</li>
<li>The author responds to review comments within <strong>24h</strong> on working days.</li>
</ul>
<h2>2. Git Conventions &amp; Conflict Protocol</h2>
<h3>Branch protection</h3>
<ul>
<li><code>main</code> is protected: no direct pushes, PR + approval + green CI required.</li>
<li>PRs are merged with <strong>squash merge</strong> to keep <code>main</code> history linear.</li>
</ul>
<h3>Branch naming</h3>
<p>All branches reference the issue they close:</p>

Type | Pattern | Example
-- | -- | --
Feature | feature/<issue-number>-<short-description> | feature/42-event-map
Fix | fix/<issue-number>-<short-description> | fix/57-login-crash
Refactor | refactor/<issue-number>-<short-description> | refactor/61-repo-layer
Tests | test/<issue-number>-<short-description> | test/63-matching-tests
Chore / CI / docs | chore/<issue-number>-<short-description> | chore/12-ci-cache

</body></html># Team Process Agreement

> Living document: update it whenever the team changes a rule, and log the change in the [[Changelog](https://github.com/swent-polysocial/PolySocial/wiki/Team-Agreement/_edit#changelog)](#changelog) at the bottom.

## 1. Code Review & PR Standards

### Review checklist
Every PR must satisfy **all** of the following before it can be merged:

- **CI is green**: build, lint and all tests pass.
- **Tests with real assertions**: new logic comes with tests that actually assert behaviour (no empty or assertion-free tests).
- **Coverage**: at least **80% line coverage** and **65% branch coverage** on new code, as reported by JaCoCo/SonarCloud in CI. Overall project coverage must not decrease.
- **Bounded diff**: at most **~400 changed lines**, excluding generated files, resources and test fixtures. Larger work is split into several PRs.
- **Error handling**: failures (network, Firestore, permissions, invalid input) are handled and surfaced in the UI state, not swallowed.
- **MVVM respected**: no business logic or data access in composables; UI talks to ViewModels, ViewModels talk to repositories.
- **Author attribution**: the PR has an assignee, and commits written with someone else include a `Co-authored-by:` trailer.
- **No live network calls in tests** (see Risk 3).

### Approval rule
- At least **1 peer approval** is required before merging to `main`.
- If new commits are pushed after approval, the reviewer must **re-approve**.

### Author's role
- The author never merges their own PR without explicit approval from the reviewer.
- The author responds to review comments within **24h** on working days.

## 2. Git Conventions & Conflict Protocol

### Branch protection
- `main` is protected: no direct pushes, PR + approval + green CI required.
- PRs are merged with **squash merge** to keep `main` history linear.

### Branch naming
All branches reference the issue they close:

| Type | Pattern | Example |
|---|---|---|
| Feature | `feature/<issue-number>-<short-description>` | `feature/42-event-map` |
| Fix | `fix/<issue-number>-<short-description>` | `fix/57-login-crash` |
| Refactor | `refactor/<issue-number>-<short-description>` | `refactor/61-repo-layer` |
| Tests | `test/<issue-number>-<short-description>` | `test/63-matching-tests` |
| Chore / CI / docs | `chore/<issue-number>-<short-description>` | `chore/12-ci-cache` |

### Commit messages
We follow [[Conventional Commits](https://www.conventionalcommits.org/)](https://www.conventionalcommits.org/): `feat: …`, `fix: …`, `test: …`, `refactor: …`, `chore: …`, `docs: …`.

### Merge conflicts
1. If a branch conflicts with `main`, the author **rebases onto `main`** locally and resolves the conflicts.
2. If the resolution changes logic written by someone else, the author pings that person for a quick check.
3. Force-pushing is allowed **only on your own feature branch**, using `git push --force-with-lease`. Never force-push `main`.

## 3. Scrum Ceremonies

Sprints last one week, from Friday to Friday.

| Ceremony | When | Where | Length |
|---|---|---|---|
| Stand-up | Wednesday, 11:00–11:15 | Top of BC | 15 min |
| Sprint Review (with coaches) | Friday, 9:00–10:30 | TODO | 90 min |
| Sprint Retrospective | Friday, 10:30–11:00 | TODO | 30 min |
| Sprint Planning | Friday, 11:00–12:00 | TODO | 60 min |

- **Stand-up format**: 3 questions (What did you do? What will you do? Any blockers?). Blockers are discussed after the stand-up with only the people concerned.
- **Retrospective output**: at least one concrete action item, assigned to someone, reviewed at the next retro.

### Definition of Ready
A task can be pulled into a sprint only if it:
- has a clear description and acceptance criteria;
- is estimated;
- is small enough to be completed within one sprint.

### Definition of Done
A task is done only when:
- its PR meets the full review checklist (Section 1) and is merged into `main`;
- its acceptance criteria are met and demoable on the emulator or a device;
- related documentation (README, wiki, KDoc) is updated if needed;
- its issue is closed and moved to *Done* on the board.

## 4. Time Budget & Availability

- **Weekly commitment**: ~15–17h per member per week.
- **Exceptions**: notify the team on the group chat at least **48h in advance** in case of exam prep or personal leave, and hand over any in-progress task.
- **Communication**: the group chat is the main channel. Messages are answered within **24h** on working days.

## 5. Tooling

| What | Where |
|---|---|
| Repository | TODO: link |
| Backlog & sprint board | GitHub Projects: TODO link |
| Designs | Figma: TODO link |
| CI | GitHub Actions (+ SonarCloud) |
| Group chat | TODO |

- **Estimation**: story points (1, 2, 3, 5, 8), agreed during Sprint Planning. Anything estimated at 8 points must be split.

## 6. Roles & Rotation Plan

### Responsibilities
- **Scrum Master (SM)**
  - Runs the stand-up, retrospective and planning.
  - Tracks blockers and keeps the board up to date.
  - Makes sure the process in this document is followed.
- **Product Owner (PO)**
  - Owns and prioritizes the product backlog.
  - Writes and clarifies user stories and acceptance criteria.
  - Presents the demo at the Sprint Review and collects coach feedback into the backlog.

### Rotation
Sprints 4–10 are a proposal to confirm. Every pairing is unique, and nobody holds both roles in the same sprint.

| Sprint | Scrum Master (SM) | Product Owner (PO) |
|---|---|---|
| Sprint 1 | Konstantinos | Ayoub |
| Sprint 2 | Mohamed | Lucas |
| Sprint 3 | Mehdi | Franciszek |
| Sprint 4 | Ayoub | Mehdi |
| Sprint 5 | Lucas | Konstantinos |
| Sprint 6 | Franciszek | Mohamed |
| Sprint 7 | Konstantinos | Franciszek |
| Sprint 8 | Mohamed | Mehdi |
| Sprint 9 | Mehdi | Lucas |
| Sprint 10 | Lucas | Ayoub |

## Risk Planning & API Evaluation

This section assesses technical and external dependencies, their impact, and our team's mitigation strategy.

### API Evaluation Matrix

| API / Feature | Availability & Reliability | Cost & Quotas | Fit with Requirements | Ease of Integration | Decision & Fallback |
|---|---|---|---|---|---|
| **Google Maps SDK for Android** | Very high (Google SLA) | Map display in the Android SDK is free. Places, Geocoding and Directions calls are billed per SKU above monthly free usage caps (the former $200/month credit no longer exists). | Matches map visualization needs | Moderate (API key setup, `maps-compose`, emulator mocks) | **Proceed**: restrict the API key to our app's package and SHA-1, avoid paid SKUs where Nominatim suffices, cache results, and mock map state in automated tests. |
| **Nominatim / OpenStreetMap** | High, but strict usage policy (max 1 req/sec) | Free (open data) | Sufficient for geocoding, reverse geocoding and search | Easy (REST/HTTP + OkHttp/JSON parser) | **Proceed**: send a custom `User-Agent`, **no autocomplete / search-as-you-type** (forbidden by the policy), debounce and cache queries, and display OSM attribution in the UI. Mock all responses in CI. |
| **Firestore & Firebase Auth** | High (Google Cloud) | **Blaze plan (pay-as-you-go) with a budget alert** (e.g. 5 CHF/month), required for Cloud Functions and Cloud Storage. Expected usage stays within free quotas. | Native fit for MVVM realtime data, chat and user state | Easy (Firebase Android SDK + Jetpack Compose) | **Proceed**: set strict security rules early, test them with the Firebase Local Emulator Suite, and enable offline persistence. |
| **Cloud Storage for Firebase** (photos) | High (Google Cloud) | Requires Blaze plan; storage and download bandwidth are billed above free quotas | Needed for event and profile photos | Easy (Firebase Android SDK) | **Proceed**: compress and resize images client-side before upload, enforce file size and type limits in Storage security rules, and cache thumbnails. |
| **Firebase Cloud Messaging** (if notifications are added) | High (Google) | Free | Chat messages, event reminders, match results | Moderate (service setup, token management, Android 13+ notification permission) | **Evaluate** when notifications enter the backlog. Fallback: in-app notification list only. |

---

### Key Technical Risks & Feasibility Assessment

1. **Complex Group Matching Algorithm**
   - **Risk:** high algorithmic complexity, slow local processing, or tricky edge cases (e.g., uneven party sizes).
   - **Team Resources & Knowledge:** strong algorithmic baseline across the team.
   - **Mitigation:** implement a simple deterministic heuristic (first-fit / tag overlap) in Sprints 1–2, then optimize. Keep the algorithm in a pure, framework-free module so it is fully unit-testable. Run it server-side in Cloud Functions (Blaze plan) or in a dedicated background repository worker.

2. **Offline Mode & Data Synchronization**
   - **Risk:** inconsistent local state, network failure while syncing edits, or race conditions.
   - **Team Resources & Knowledge:** moderate knowledge of Room and the Firestore offline cache.
   - **Mitigation:** rely primarily on Firestore's built-in offline cache before implementing a custom Room/SQLite cache. Use transactions for concurrent updates (e.g., joining a group with limited spots). Design UI state to display loading and offline indicators.

3. **Rate Limits & CI Test Failures (External APIs)**
   - **Risk:** running automated CI test suites against live APIs causes quota exhaustion or random test failures due to network latency.
   - **Team Resources & Knowledge:** covered in B2/B3 (MockK, mocked OkHttpClient).
   - **Mitigation:** enforced via the PR review checklist:
     - zero live network calls in tests;
     - all API clients tested with canned JSON responses or MockWebServer;
     - Firestore, Auth and Storage tested against the **Firebase Local Emulator Suite**, both locally and in CI.

4. **Privacy & Data Protection**
   - **Risk:** we handle student profiles, photos, chat messages and locations, which are personal data under the Swiss nLPD.
   - **Mitigation:**
     - collect only what features need;
     - no precise location tracking beyond what the user explicitly shares;
     - provide account and data deletion;
     - enforce visibility through security rules, not just the UI;
     - write a short privacy notice in the app.

5. **Content Moderation & Abuse**
   - **Risk:** chat and photo uploads can be misused (spam, harassment, inappropriate content), and fake association accounts could appear.
   - **Mitigation:**
     - report and block features for users and content;
     - verify association accounts (e.g., manual approval);
     - rate-limit message and upload creation in security rules or Cloud Functions.

6. **Security Rules Complexity**
   - **Risk:** group chats, group membership and student/association roles make Firestore and Storage rules complex and easy to get wrong, which can leak data or break features.
   - **Mitigation:** version the rules in the repo, review them like code, and cover them with emulator-based rules tests in CI.

7. **Team Availability & Bus Factor**
   - **Risk:** exam periods or absences stall critical modules owned by a single person.
   - **Mitigation:**
     - 48h notice rule (Section 4);
     - every critical module (auth, matching, chat, map) has a second person who has reviewed its code;
     - keep the wiki and README up to date.

---

## Changelog

| Date | Change |
|---|---|
| Sprint 1 | Initial agreement. |
| Sprint 1 | Clarified coverage and diff rules; unified branch naming; added Definition of Ready/Done, roles, tooling; completed rotation; updated API matrix (Blaze plan, Cloud Storage, Maps pricing, Nominatim policy); added privacy, moderation, security-rules and team risks. |