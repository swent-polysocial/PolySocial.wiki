This section assesses technical and external dependencies, their impact, and our team's mitigation strategy.

## API Evaluation Matrix

| API / Feature | Availability & Reliability | Cost & Quotas | Fit with Requirements | Ease of Integration | Decision & Fallback |
|---|---|---|---|---|---|
| **Mapbox Maps SDK for Android** (replaces Google Maps, decided 2026-10-07 in [#50](https://github.com/swent-polysocial/PolySocial/issues/50)) | High | Billed separately from Google Cloud, by monthly active users; the card-free account allows 100 monthly active mobile users. No spending cap, only usage notifications, so the team sets its own thresholds. | Matches map visualization needs, with a Compose extension; geocoding stays on Nominatim | Moderate (public `pk.` token read from the git-ignored `local.properties` into a generated string resource; an empty token builds and shows a setup state, so CI needs no token) | **Proceed**: one signup public token for the prototype, a dedicated token with only `styles:read` and `fonts:read` before production, telemetry and geofencing disabled, logo and attribution visible, no tile prefetching or offline regions. |
| **Nominatim / OpenStreetMap** | High, but strict usage policy (max 1 req/sec) | Free (open data) | Sufficient for geocoding, reverse geocoding and search | Easy (REST/HTTP + OkHttp/JSON parser) | **Proceed**: send a custom `User-Agent`, **no autocomplete / search-as-you-type** (forbidden by the policy), debounce and cache queries, and display OSM attribution in the UI. Mock all responses in CI. |
| **Firestore & Firebase Auth** | High (Google Cloud) | **Blaze plan (pay-as-you-go) with a budget alert** (e.g. 5 CHF/month), required for Cloud Functions and Cloud Storage. Expected usage stays within free quotas. | Native fit for MVVM realtime data, chat and user state | Easy (Firebase Android SDK + Jetpack Compose) | **Proceed**: set strict security rules early, test them with the Firebase Local Emulator Suite, and enable offline persistence. |
| **Cloud Storage for Firebase** (photos) | High (Google Cloud) | Requires Blaze plan; storage and download bandwidth are billed above free quotas | Needed for event and profile photos | Easy (Firebase Android SDK) | **Proceed**: compress and resize images client-side before upload, enforce file size and type limits in Storage security rules, and cache thumbnails. |
| **Firebase Cloud Messaging** (if notifications are added) | High (Google) | Free | Chat messages, event reminders, match results | Moderate (service setup, token management, Android 13+ notification permission) | **Evaluate** when notifications enter the backlog. Fallback: in-app notification list only. |

## Key Technical Risks & Feasibility Assessment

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
     - 48h notice rule ([Time Budget & Availability](Time-Budget-and-Availability));
     - every critical module (auth, matching, chat, map) has a second person who has reviewed its code;
     - keep the wiki and README up to date.
