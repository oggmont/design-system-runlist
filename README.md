# design-system-runlist

**System design** for **Runlist**, the music-db playlist platform. The platform is built on a PostgreSQL music catalog (artists, albums, songs, tracks, people, genres, labels) and the social layer around it (users, playlists, collaborators, libraries, follows). This repository covers two layers on top of that database:

1. **The REST API**: the HTTP interface to the database.
2. **The web UI**: the app people use to collect songs into playlists, share them, and keep five favorites on their profile.


This repository holds design only, with no implementation. Each layer has one source of truth: **[API-Design.md](API-Design.md)** for the API and **[UI-Design.md](UI-Design.md)** for the UI. This README is a summary and a way into both.

---

## Contents

- [What's in this repo](#whats-in-this-repo)
- [System overview](#system-overview)
- [UI at a glance](#ui-at-a-glance)
- [API design at a glance](#api-design-at-a-glance)
- [Resources](#resources)
- [Conventions](#conventions)
- [Access rules](#access-rules)
- [Errors](#errors)
- [Open items](#open-items)
- [Environments](#environments)
- [Related repositories](#related-repositories)
- [Related material](#related-material)
- [Contributing](#contributing)

---

## What's in this repo

```
.
├── README.md              this overview
├── CLAUDE.md              guidance for Claude Code, including the rule for changes to the other repos
├── API-Design.md          API: the specification (source of truth)
├── REQUIREMENTS.md        API: every requirement from the design and the Spring implementation, with IDs
├── API-Test-Design.md     API: test cases for every endpoint, for a Tavern or JUnit suite
├── DB-Design.md           DB: schema changes for the UI and API (triggers, functions, views, migration order)
├── UI-Design.md           UI: screens, rules, wireframes, API mapping and gaps (source of truth)
├── UI-Test-Design.md      UI: end-to-end test cases for every screen and flow, for a Selenium or TestCafe suite
└── ui/
    ├── UX-Research.md     UI: problem, personas, jobs to be done, user stories
    ├── User-Flows.md      UI: flow diagrams (sign up, add a song, favorite with the limit of 5…)
    ├── Design-System.md   UI: tokens, type, components, copy guidelines
    └── mockups/
        └── index.html     UI: clickable mockups of every v1 screen, two visual proposals
```

| File | Purpose |
|---|---|
| [API-Design.md](API-Design.md) | The complete API specification: conventions, every endpoint with request and response examples, the SQL behind each one, and how database errors map to HTTP. It includes the changes the web UI needs (favorites, visibility, limits, random picks, song search, login), marked **(UI)**. |
| [REQUIREMENTS.md](REQUIREMENTS.md) | Every API requirement, from this design and from the `restapi-spring-runlist` implementation, with an ID each and a list of where the two differ. |
| [API-Test-Design.md](API-Test-Design.md) | The API test design: fixtures, standard negative cases, and the test cases of every endpoint (a happy path plus unauthenticated, invalid and empty input, not found, forbidden, stale versions and limits), with IDs, tags and how to build the suite in Python (Tavern) or Java (JUnit 5). |
| [DB-Design.md](DB-Design.md) | The database changes the UI and API need, with their SQL: the limits, visibility that follows favorites, random picks, song search, indexes, and the API-owned `auth` schema for JWT login. Written to be moved into the database project later. |
| [UI-Design.md](UI-Design.md) | The UI specification for v1: product rules, information architecture, every screen (wireframe, behavior, states, API calls), shared patterns, accessibility, and the API changes the UI needs. |
| [UI-Test-Design.md](UI-Test-Design.md) | The UI's end-to-end test design: fixtures, roles and permissions, locators, standard negative cases, and the test cases of every flow (a happy path plus signed out, invalid and empty input, not found, role, limits, stale data and failures), with IDs, tags and how to build the suite in Python or Java with Selenium, or in TestCafe. Written against the build in prod. |
| [ui/UX-Research.md](ui/UX-Research.md) | Problem statement, personas, jobs to be done, user stories with acceptance criteria, success measures, assumptions to test. |
| [ui/User-Flows.md](ui/User-Flows.md) | Mermaid diagrams of the main flows, including limits and failures. |
| [ui/Design-System.md](ui/Design-System.md) | Color and type tokens for both visual proposals, components and their states, motion, copy guidelines. |
| [ui/mockups/index.html](ui/mockups/index.html) | Self-contained clickable mockups. Open the file in a browser; no build or install. |
| [README.md](README.md) | This overview. |
| [CLAUDE.md](CLAUDE.md) | Guidance for Claude Code working in this repo, including the rule for changes that affect the database or API repositories. |

---

## System overview

```mermaid
flowchart LR
    UI["Web UI<br/>(UI-Design.md)<br/>React, implemented in ui-react-runlist"] -- "HTTPS + JSON<br/>Bearer JWT" --> API["REST API /api/v1<br/>(API-Design.md)<br/>implemented in restapi-spring-runlist"]
    API -- "SQL: tables, views,<br/>functions, triggers" --> DB[("PostgreSQL<br/>music-db<br/>(db-postgresql-runlist)")]
```

| Layer | Designed in | Implemented in |
|---|---|---|
| Web UI | [UI-Design.md](UI-Design.md), [UI-Test-Design.md](UI-Test-Design.md) and [ui/](ui/) | [ui-react-runlist](https://github.com/oggmont/ui-react-runlist) (React) |
| REST API | [API-Design.md](API-Design.md), [REQUIREMENTS.md](REQUIREMENTS.md), [API-Test-Design.md](API-Test-Design.md) | [restapi-spring-runlist](https://github.com/oggmont/restapi-spring-runlist) (Spring Boot) |
| Database | [data-model.md](https://github.com/oggmont/db-postgresql-runlist/blob/main/docs/data-model.md) in the database project; the changes for the UI and API in [DB-Design.md](DB-Design.md) | [db-postgresql-runlist](https://github.com/oggmont/db-postgresql-runlist) (PostgreSQL) |

---

## UI at a glance

**The product:** an unlimited catalog of songs that you search or browse, and collect into playlists. Playlists are private until someone favorites them. Your favorites, your own playlists and other people's, appear on your profile A–Z. A playlist stays public while anyone has it as a favorite, so others can open, share and favorite it.

| Rule | Limit |
|---|---|
| Favorite playlists per person (own and others' combined) | **5** |
| Songs per playlist | **20** |
| Playlists a person owns | **20** |
| Visibility | **Private** by default; a playlist is public while at least one person (its owner or anyone else) has it as a favorite |

**v1 screens:** Login · Sign up · Home (favorites, songs for you, playlists to discover, your other playlists) · Songs (search, or random songs; the add menu puts the last used playlist first, then all playlists A–Z) · Create playlist (a dialog from the button at the top of every page) · Discover playlists · Playlist (name in large type, owner, songs; the owner can edit its details) · Profile (picture, name in large type, five favorites).

**Decided** (see the [Decision log](UI-Design.md#decision-log)): React for the front end, the API's own login for now, and the *Sleeve* visual direction.

**Built:** v1 runs in prod (UI build `aa6bc64`, deployed 2026-12-02; API build `7a59337`, deployed 2026-11-14), and UI-Design.md describes that build. Its end-to-end tests are designed in [UI-Test-Design.md](UI-Test-Design.md).

**Mockups:** [ui/mockups/index.html](ui/mockups/index.html), on desktop and phone. *Sleeve* (light, covers first, top navigation) is the **chosen** direction. *Gig poster* (dark, dense, sidebar) is kept for reference.

**What the UI needs from the API:** the three limits, random songs and random playlists, the "last used" playlist, a list of another user's favorites, visibility that follows the owner's favorites, and song search results with full song details. They are now specified in API-Design.md ([Changes for the web UI](API-Design.md#changes-for-the-web-ui), endpoints marked **(UI)**), and listed with the UI's reasons as G-01 to G-12 in [API changes the UI needs](UI-Design.md#api-changes-the-ui-needs). In the UI a **favorite** is the API's **playlist follow**, and a **song** is the API's **track**.

---

## API design at a glance

- **The database model drives the design.** Every endpoint lists the table, view or function it reads or writes (`playlist_summary`, `track_detail`, `album_summary`, `search_catalog(...)`, `playlist_can_view(...)`, …). Most read endpoints are a single query against a view.
- **The database enforces the rules.** Uniqueness, foreign keys, check constraints, role checks and deferred integrity rules all live in PostgreSQL. The API translates their errors (by SQLSTATE and constraint name) into HTTP responses and doesn't re-implement the checks.
- **Triggers keep counters right.** `follower_count`, `following_count`, `updated_at`, playlist positions on append, and `track.composer` are maintained by triggers. The API never writes them.
- **Optimistic concurrency for playlists.** `playlist.version` is exposed as an `ETag`, and writes send `If-Match`. A stale version gets `412 Precondition Failed`.
- **Private things stay invisible.** A playlist the caller can't see returns `404`, not `403`, so its existence isn't leaked.
- **Examples are illustrative.** The users and playlists in the spec (ana.garcia, ben.carter, *Road Trip* = playlist 20…) and its IDs come from an earlier seed. Today's seed is one listener's Spotify library (`oscargm` and 20 playlists) and its catalog, plus five listeners named after Spider-Man characters with 13 public playlists ([DB-11](DB-Design.md#db-11-community-seed)), so look IDs up by slug (`the-beatles`, `abbey-road`) rather than copying them from the spec. See [About the data](https://github.com/oggmont/db-postgresql-runlist/blob/main/docs/data-model.md#about-the-data).

---

## Resources

All paths are relative to the base URL **`/api/v1`**. Each group links to its section in the spec.

| Group | Main paths | Summary |
|---|---|---|
| [Authentication](API-Design.md#authentication-auth) | `/auth/login`, `/auth/refresh`, `/auth/logout` | Log in with a password; JWT access tokens and single-use refresh tokens. |
| [Account](API-Design.md#account-me) | `POST /users`, `/me`, `/me/password`, `/me/playlists`, `/me/feed` | Sign up (no token needed), edit or delete your profile, change your password, list your playlists, see a feed of recent additions. |
| [Users](API-Design.md#users) | `/users/{username}`, `…/playlists`, `…/followers`, `…/following` | Public profiles and their public playlists and social graph. |
| [Playlists](API-Design.md#playlists) | `/playlists`, `/playlists/{id}`, `/playlists/shared/{share_token}`, `…/share-token`, `…/copy` | Create, read, edit, delete, share by link, rotate the link, copy. |
| [Playlist tracks](API-Design.md#playlist-tracks) | `/playlists/{id}/tracks`, `…/tracks/move`, `…/tracks/{position}` | Ordered entries: add (append or insert), move, remove one entry or every occurrence of a track. |
| [Collaborators](API-Design.md#collaborators) | `/playlists/{id}/collaborators/{username}` | Add editors or viewers, change roles, remove or leave. |
| [Library](API-Design.md#library) | `/me/tracks`, `/me/tracks/contains`, `/me/albums` | Liked tracks and saved albums (idempotent `PUT` / `DELETE`). |
| [Follows](API-Design.md#follows) | `/me/following/{playlists,artists,users}/…`, `/playlists/{id}/followers` | Follow and unfollow playlists, artists and users. |
| [Catalog](API-Design.md#catalog) | `/artists`, `/albums`, `/tracks`, `/songs`, `/people`, `/genres`, `/labels` | Read-only, public browsing of the music catalog. |
| [Search](API-Design.md#search) | `/search?q=` | One accent-insensitive search across every kind of resource. |
| [Reference data](API-Design.md#reference-data) | `/reference/{name}` | Allowed values for dropdowns and validation (countries, roles, visibilities…). |
| [Administration](API-Design.md#catalog-administration) | `/admin/…`, `/admin/users/{username}/…` | Catalog writes (role `curator` or `admin`), and account roles and passwords (role `admin`). |

The full table of methods, paths and required auth is the [endpoint index](API-Design.md#endpoint-index).

### Domain vocabulary

- **Song**: a composition, with its writing credits.
- **Track**: one recording of a song on one album. Playlists and libraries hold **tracks**, not songs.
- **Playlist entry**: a track at a **position**. The same track can appear more than once, so entries are identified by position.
- **Artist**: a group or a solo act. A solo artist links to a **person**, and groups list their members (one row per stint).

---

## Conventions

Summarised from [Conventions](API-Design.md#conventions):

| Topic | Rule |
|---|---|
| Format | JSON, UTF-8, `snake_case` field names that match the column names. |
| Time | ISO 8601 in UTC, e.g. `"2026-11-05T20:43:11Z"`. |
| Durations | `duration_ms`, plus a display string (`"4:20"`) where a view provides one. |
| Auth | `Authorization: Bearer <JWT>`. The API issues the JWT itself (`POST /auth/login`: 15-minute HS256 access token plus an opaque refresh token). The token's `sub` maps to `app_user.auth_subject`. The music schema never stores passwords; the API keeps hashes in its own `auth` schema. |
| URL keys | `username` for users, `slug` for artists and labels, numeric IDs for playlists, albums, tracks, songs, people and genres. |
| Pagination | `?limit=` (default 20, max 100) and `?offset=`. Responses look like `{ items, limit, offset, total }`. Lists that change often also accept a keyset cursor. |
| Concurrency | `ETag` / `If-Match` on playlist writes, using `playlist.version`. Compare versions; don't compute them. |

Catalog reads and public-playlist reads work without a token. Everything under `/me` and every write needs one.

---

## Access rules

| `visibility` | Who can open it | Listed on profile and in search |
|---|---|---|
| `public` | everyone | yes |
| `unlisted` | anyone with the share link, plus the owner and collaborators | no |
| `private` | the owner and collaborators | no |

| Role | Can do |
|---|---|
| **owner** | Everything: edit details and visibility, manage collaborators, rotate the share link, delete. Only the owner receives `share_token`. |
| **editor** | Add, move and remove tracks. |
| **viewer** | Open the playlist, even when it's private. |

---

## Errors

Every error uses one envelope:

```json
{ "error": { "code": "forbidden", "message": "Only the owner and editors can add tracks to this playlist." } }
```

| Database condition | HTTP |
|---|---|
| `23505` unique_violation | `409 Conflict` |
| `23503` foreign_key_violation | `422` (bad body value) or `404` (bad URL value) |
| `23514` check_violation, `23P01` exclusion_violation, `23000` integrity_constraint_violation | `422` |
| `42501` insufficient_privilege | `403 Forbidden` |
| No rows updated by a versioned write | `412 Precondition Failed` (or `404` if the row is gone) |

The full table is in [Mapping database errors to HTTP](API-Design.md#mapping-database-errors-to-http).

---

## Open items

- **Username renames.** Usernames are permanent because they appear in URLs. Allowing renames would also need redirects.
- **API integration tests and the seed.** The API's integration tests were written for the earlier seed (Abbey Road = album 359, oscargm = user 8), and many fail against today's Spotify seed. CI runs them without blocking the deploy; only the unit tests gate it. See REQUIREMENTS.md TST-04. [API-Test-Design.md](API-Test-Design.md) is written to work with any seed.
- **Open UI questions.** For example, whether people should be told when a favorite they had becomes private. See [Open questions](UI-Design.md#open-questions).
- **Known gaps found by the test suites.** Seven in the UI ([Known gaps in the build](UI-Design.md#implementation-notes-react)) and ten in the API ([REQUIREMENTS.md §24](REQUIREMENTS.md#24-design-vs-implementation)). All but three are fixed in the implementation repos and wait for the next deploy; still open: UI F-03 (Q-13, a rename under an open Edit dialog), API F-04 (anonymous calls to unknown routes get `401`).

---

## Environments

Runlist has two environments. **Use dev for everything except real use**, so prod stays inside the GCP free tier and doesn't get billed.

| Environment | Where it runs | What it's for |
|---|---|---|
| **dev** | Docker on your own machine (not GCP): the database (db-postgresql-runlist, `make up`), the API (restapi-spring-runlist, `make up`, http://localhost:8081) and the UI (ui-react-runlist, `make up`, http://localhost:5173) | Development, testing, trying changes, demos, end-to-end and load tests. Free; use it as much as you like. |
| **prod** | GCP project `runlist-514701` (free tier): the UI at https://runlist-ui-894040023319.us-central1.run.app, the API on Cloud Run (internal only), PostgreSQL on the e2-micro VM `runlist-db` | Real use, a few sessions a week. |

Rules for prod:

- **Keep usage light.** Don't point tests, scripts, load tests or e2e suites at prod, and don't use it to debug. Reproduce problems in dev. Heavy traffic can push it out of the free tier: Cloud Run CPU time, outbound traffic and logs are billed beyond the free amounts.
- **Every push to `main` of the UI or the API deploys to prod**, through the GitHub Actions workflows (pushes that only change Markdown files don't). Check changes in dev first, and group them instead of pushing many small deploys.
- **Prod data is real.** It holds what people did in the app. Don't reset or edit it to test something; back it up before any change (db-postgresql-runlist's workflow, `backup` action).
- A budget alert (about $1 a month) emails the billing account if prod starts costing money. It only alerts; it doesn't stop anything.

This repository is documentation only and isn't deployed. The environments apply to the three implementation repositories below.

---

## Related repositories

Runlist is twelve repositories: this design, the three layers that implement it, and eight test suites built from the test designs. Clone them side by side (each one finds its siblings as `../<name>`):

```
src/
├── design-system-runlist      the design (this repo)
├── db-postgresql-runlist      PostgreSQL: schema, seed, GCP deployment
├── restapi-spring-runlist     REST API: Spring Boot
├── ui-react-runlist           web UI: React
├── test-restapi-*             API test suites (5)
└── test-ui-*                  UI end-to-end suites (3)
```

**The platform**

| Layer | Repository | Stack | What it owns |
|---|---|---|---|
| Design | [design-system-runlist](https://github.com/oggmont/design-system-runlist) | Markdown, HTML mockups | The API contract, the UI, the database changes, the requirements and both test designs (this repo). |
| Database | [db-postgresql-runlist](https://github.com/oggmont/db-postgresql-runlist) | PostgreSQL 17, Docker | The schema, views, functions, triggers and seed data, and the GCP deployment of the whole platform (`deploy/gcp/`). |
| REST API | [restapi-spring-runlist](https://github.com/oggmont/restapi-spring-runlist) | Java 25, Spring Boot 4, Flyway | The implementation of [API-Design.md](API-Design.md): JWT login with roles, and its own `auth` schema. |
| Web UI | [ui-react-runlist](https://github.com/oggmont/ui-react-runlist) | React 19, Vite, TanStack Query, Radix | The implementation of [UI-Design.md](UI-Design.md) and the [mockups](ui/mockups/index.html), on desktop, tablet and phone. It calls the REST API. |

**The test suites.** Each runs against the local dev stack only (it refuses any other host), creates and deletes its own data, and has a manual GitHub Actions pipeline that starts the whole stack in the runner. Where the build differs from the design, the test keeps asserting the design and is tracked as a known issue in its `docs/FINDINGS.md`; `docs/COVERAGE.md` maps every design case to its test.

| Suite | Repository | Stack | Built from |
|---|---|---|---|
| API | [test-restapi-java](https://github.com/oggmont/test-restapi-java) | Java, JUnit 6, REST Assured, JSON Schema, Allure 3 | [API-Test-Design.md](API-Test-Design.md): all 536 cases |
| API | [test-restapi-javascript](https://github.com/oggmont/test-restapi-javascript) | Node.js built-ins only: `node:test`, `fetch`, `node:assert`; Ajv, Allure 3 | the same 536 cases |
| API | [test-restapi-python](https://github.com/oggmont/test-restapi-python) | Python, pytest, Tavern (YAML), JSON Schema, Allure 3 | the same 536 cases |
| API | [test-restapi-robot](https://github.com/oggmont/test-restapi-robot) | Robot Framework (Gherkin), pabot, JSON Schema, Allure 3 | the same 536 cases |
| API | [test-restapi-postman](https://github.com/oggmont/test-restapi-postman) | Postman collection, Newman | every endpoint, happy paths only |
| UI | [test-ui-selenium](https://github.com/oggmont/test-ui-selenium) | Java, JUnit 6, Selenium 4, Page Objects, axe-core, Allure 3 | [UI-Test-Design.md](UI-Test-Design.md): all 256 cases |
| UI | [test-ui-testcafe](https://github.com/oggmont/test-ui-testcafe) | TestCafe, JavaScript, Testing Library, axe-core, Allure 3 | the same 256 cases |
| UI | [test-ui-cypress](https://github.com/oggmont/test-ui-cypress) | Cypress, JavaScript, Testing Library, axe-core, Allure 3 | the same 256 cases |

**How design changes reach them:**
- When a design change here affects the database, the API or the UI, it comes with a **proposed change written in this repo**, where applicable:
  - for the database, a DB-xx section in [DB-Design.md](DB-Design.md);
  - for the API, the contract in [API-Design.md](API-Design.md), plus a note in [REQUIREMENTS.md](REQUIREMENTS.md) where the implementation will differ until it's updated;
  - for the UI, the rules, screens and decisions in [UI-Design.md](UI-Design.md) and the [mockups](ui/mockups/index.html).
- The other repositories are **not changed as part of a design change**; it's usually better to leave them alone. They are updated from these proposals later, on purpose.
- Any change in those repositories (edits, migrations, commits, pull requests) needs the owner's **permission first**, each time.
- A test suite changes with its test design: a new or changed case here (T-xx, UT-xx) is built there, and the suite's coverage check reports any case without a test.

---

## Related material

The spec refers to files in the database repository, [db-postgresql-runlist](https://github.com/oggmont/db-postgresql-runlist). The links point there:

- [docs/data-model.md](https://github.com/oggmont/db-postgresql-runlist/blob/main/docs/data-model.md): the data model, the limits and visibility rules as built, and [About the data](https://github.com/oggmont/db-postgresql-runlist/blob/main/docs/data-model.md#about-the-data) (what the seed holds)
- [docs/music-db-schema.jpg](https://github.com/oggmont/db-postgresql-runlist/blob/main/docs/music-db-schema.jpg): schema diagram
- [db/queries/examples.sql](https://github.com/oggmont/db-postgresql-runlist/blob/main/db/queries/examples.sql): example queries mentioned by number (e.g. example 10, the recursive genre CTE; example 23, recent additions)

---

## Contributing

1. Change the design in its source of truth first: [API-Design.md](API-Design.md) for the API, [UI-Design.md](UI-Design.md) for the UI.
2. A UI change that needs something new from the API goes in the UI's [API changes the UI needs](UI-Design.md#api-changes-the-ui-needs) table first, then into API-Design.md once it's agreed.
3. Keep the mockups ([ui/mockups/index.html](ui/mockups/index.html)) and the tokens in [ui/Design-System.md](ui/Design-System.md) in step with the screen specs.
4. Update this README only if the change affects the overview (a new resource group, a new screen, a new convention, a new open item).
5. A change that needs the database goes in [DB-Design.md](DB-Design.md) as a new DB-xx section with its SQL, undo and check, and API-Design.md links to it instead of repeating the SQL. Don't change the [database or API repositories](#related-repositories) directly; ask the owner first.
6. Examples are illustrative: reuse the example users and playlists (ana.garcia, ben.carter, *Road Trip*…) and don't present IDs as checkable against the seed. Catalog facts about The Beatles, Pink Floyd, José José and Daft Punk are real in the current seed.
7. When an endpoint changes, update its cases in [API-Test-Design.md](API-Test-Design.md). When a screen, rule or UI text changes, update its cases in [UI-Test-Design.md](UI-Test-Design.md).
