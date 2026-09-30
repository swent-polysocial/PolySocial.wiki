# Team Process Agreement

## 1. Code Review & PR Standards
- **Review checklist**: Every PR must satisfy the review criteria (passing tests with actual assertions, bounded diff, error handling, MVVM respect, and author attribution, the CI must be green, no coverage downgrade, at least 80% of branch coverage for branch coverage, 65% for path coverage).
- **Approval rule**: At least 1 peer approvals required before merging to `main`.
- **Author's role**: The author never merges their own PR without explicit approval from the reviewer.

## 2. Git Conventions & Conflict Protocol
- **Branch naming**:
  - Features: `feature/<short-description>`
  - Fixes: `fix/<issue-number>-<short-description>`
- **Merge conflicts**: If a branch conflicts with `main`, the author rebases `main` locally, resolves conflicts, and pings the author of the conflicting commit before pushing.

## 3. Scrum Ceremonies
- **Stand-ups**: Every Wednesday from 11:00 AM to 11:15 AM at top of BC.
- **Format**: 3 questions (What did you do? What will you do? Any blockers?).
- **Sprint Review**: With coaches every Friday from 9:00 AM to 10:30 AM.
- **Sprint Retrospective**: After the review, from 10:30 AM to 11:00 AM.
- **Sprint Planning**: After retrospective, from 11:00 AM to 12:00 AM.

## 4. Time Budget & Availability
- **Weekly commitment**: ~15–17h per member per week.
- **Exceptions**: Notify the team on the group chat at least 48h in advance in case of exam prep or personal leaves.

## 5. Role Rotation Plan
| Sprint | Scrum Master (SM) | Product Owner (PO) |
|---|---|---|
| Sprint 1 | [Konstatinos] | [Ayoub] |
| Sprint 2 | [Mohamed] | [Lucas] |
| Sprint 3 | [Mehdi] | [Franciszek] |
| Sprint 4 | [Nom 1] | [Nom 2] |
| Sprint 5 | [Nom 3] | [Nom 4] |
| Sprint 6 | [Nom 5] | [Nom 6] |
| Sprint 7 | [Nom 1] | [Nom 2] |
| Sprint 8 | [Nom 3] | [Nom 4] |
| Sprint 9 | [Nom 5] | [Nom 6] |
| Sprint 10 | [Nom 5] | [Nom 6] |

## Risk Planning & API Evaluation

This section assesses technical and external dependencies, their impact, and our team mitigation strategy.

### API Evaluation Matrix

| API / Feature | Availability & Reliability | Cost & Quotas | Fit with Requirements | Ease of Integration | Decision & Fallback |
|---|---|---|---|---|---|
| **Google Maps SDK** | Very High (Google SLA) | Free tier ($200 credit/mo), risk if unbounded requests occur | Matches map visualization needs | Moderate (API key setup, Compose integration, emulator mocks) | **Proceed**: Use API key restrictions, cache queries, and mock map state in automated tests. |
| **Nominatim / OpenStreetMap** | High, but rate limits apply (1 req/sec max) | Free (Open Source) | Sufficient for reverse geocoding & search | Easy (REST/HTTP + OkHttp/JSON parser) | **Proceed**: Must provide a custom `User-Agent`. Mock all responses in CI. |
| **Tequila / EPFL Login** | High (EPFL internal) | Free (academic) | Exact fit if restricted to EPFL community | Hard (custom OAuth2/Tequila redirect protocols, local token storage) | **Proceed with caution**: Fallback to Firebase Auth (Google / Email) if integration delays Sprint 1 goals. |
| **Firestore & Firebase Auth** | High (Google Cloud) | Free tier (Spark plan) adequate for project scope | Native fit for MVVM realtime data & user state | Easy (Firebase Android SDK + Jetpack Compose) | **Proceed**: Set up strict security rules early; ensure offline persistence is enabled. |

---

### Key Technical Risks & Feasibility Assessment

1. **Complex Group Matching Algorithm**
   - **Risk:** High algorithmic complexity, slow local processing, or tricky edge cases (e.g., uneven party sizes).
   - **Team Resources & Knowledge:** Strong algorithmic baseline across the team.
   - **Mitigation:** Implement a simple deterministic heuristic (first-fit/tag-overlap) in Sprint 1/2, then optimize. Perform matching server-side (Cloud Functions) or in a dedicated background repository worker.

2. **Offline Mode & Data Synchronization**
   - **Risk:** Inconsistent local state, network failure while syncing edits, or race conditions.
   - **Team Resources & Knowledge:** Moderate knowledge of Room / Firestore offline cache.
   - **Mitigation:** Rely primarily on Firestore’s built-in offline caching mechanism before implementing custom local SQLite caches. Design UI state to gracefully display loading/offline indicators.

3. **Rate Limits & CI Test Failures (External APIs)**
   - **Risk:** Running automated CI test suites against live APIs causes quota exhaustion or random test failures due to network latency.
   - **Team Resources & Knowledge:** Covered in B2/B3 (MockK, mocked OkHttpClient).
   - **Mitigation:** Strict enforcement via PR review checklist: zero live network calls in unit tests; all API clients must be tested using canned JSON responses or MockWebServer.