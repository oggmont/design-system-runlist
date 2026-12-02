# UI Test Design

End-to-end test cases for the **Runlist web UI**, written so they can be built as an automated browser suite in **Python with Selenium** (pytest), **Java with Selenium** (JUnit 5) or **TestCafe** (JavaScript or TypeScript). Every user flow has a happy path and its basic negative cases: **signed out**, **invalid** and **empty** input, plus not found, role (a control that must not be there), limits, stale data and failures where the flow has them. Each case checks one behavior in a few steps; longer journeys are split into separate cases.

The expected results come from [UI-Design.md](UI-Design.md) (screens, rules BR-xx, decisions D-xx), the flows in [ui/User-Flows.md](ui/User-Flows.md) (F1–F8), the user stories in [ui/UX-Research.md](ui/UX-Research.md) (US-xx) and the copy in [ui/Design-System.md](ui/Design-System.md). The UI text quoted here is the text of the build running in prod ([Version under test](#2-version-under-test)). The API behind the UI has its own suite: [API-Test-Design.md](API-Test-Design.md).

**Contents**

1. [Scope](#1-scope)
2. [Version under test](#2-version-under-test)
3. [Environment](#3-environment)
4. [Principles](#4-principles)
5. [Test data and fixtures](#5-test-data-and-fixtures)
6. [Roles and permissions](#6-roles-and-permissions)
7. [Locators](#7-locators)
8. [Standard negative cases](#8-standard-negative-cases)
9. [IDs, tags and priorities](#9-ids-tags-and-priorities)
10. [Flow inventory](#10-flow-inventory)
11. [Test cases by flow](#11-test-cases-by-flow)
12. [Cross-cutting tests](#12-cross-cutting-tests)
13. [Design vs. build](#13-design-vs-build)
14. [Open questions](#14-open-questions)
15. [Building the suite: Python + Selenium](#15-building-the-suite-python--selenium)
16. [Building the suite: Java + Selenium](#16-building-the-suite-java--selenium)
17. [Building the suite: TestCafe](#17-building-the-suite-testcafe)

---

## 1. Scope

**In scope**

- Every route and screen of v1: S1 Login, S2 Sign up, S3 Home, S4 Songs (random and search), S5 Create playlist, S6 Discover, S7 Playlist, S8 Profile, and the not-found page.
- The dialogs and shared patterns: Add to playlist, Edit details, Replace a favorite, Last favorite, Log in to favorite, confirmations, toasts with Undo.
- Roles: signed out, signed in, playlist owner, people who have a playlist as a favorite, collaborators created through the API, and the account role `admin`.
- Session behavior: return-to after login, reload, a new tab, an ended session, logout.
- The phone (390 px) and tablet (700 px) layouts, at the level of what's shown and where (tab bar, two-line rows, bottom sheets, full-screen dialogs).
- Resilience: a section or request that fails shows its own error and the rest of the page works.

**Out of scope**

- The API contract ([API-Test-Design.md](API-Test-Design.md)) and the database rules behind it.
- Unit and component tests: they live in ui-react-runlist (Vitest, Testing Library, MSW).
- Pixel or screenshot comparison, performance and load tests, and full accessibility audits (there is an [automated smoke](#1115-accessibility-smoke)).
- **prod.** See [Environment](#3-environment).

## 2. Version under test

The cases describe the build running in prod on **2026-12-01**:

| Layer | Repository | Commit deployed | Deployed |
|---|---|---|---|
| Web UI | ui-react-runlist | `aa6bc64` *Add selectors for automation* (`data-testid`s only; the behavior is `62521a9`'s) | 2026-12-02 (CI/CD run 46870007627) |
| REST API | restapi-spring-runlist | `7a59337` *Harden the GCP deployment* | 2026-11-14 |

Later commits on both `main` branches change Markdown only, so they didn't deploy and the code at `main` is the code in prod. Run the suite against `main` in dev. When a new UI build changes behavior, update the cases here in the same change as [UI-Design.md](UI-Design.md).

## 3. Environment

| Setting | Value |
|---|---|
| Target | **dev only**: the local Docker stack. Database `make up` in db-postgresql-runlist, API `make up` in restapi-spring-runlist, UI `make up` in ui-react-runlist. |
| UI base URL | `UI_URL`, default `http://localhost:5173` (Vite dev server). From a Selenium Grid or TestCafe container on the Docker network `music-db_default`: `http://music-ui:5173`. |
| Production image | `http://localhost:8082` (`make up-prod`; `http://music-ui-prod:8080` on the Docker network). Only the cases tagged `prodimage` use it: nginx's rate limit, SPA fallback, headers and the new-build reload. |
| API URL (for setup) | `API_URL`, default `http://localhost:8081/api/v1`. Setup and cleanup call the API directly, never through the UI's `/api` proxy, so nginx's rate limit on `/api/v1/auth/` and `/api/v1/users` doesn't apply to them. |
| Admin account | `APP_ADMIN_USERNAME` / `APP_ADMIN_PASSWORD`, the same values as the API's `.env` (the seed's `oscargm`, role `admin`). Only the `seed` cases need them, and they only read. |
| Browsers | Chrome (stable) is the reference and the only one the `intercept` cases need. Firefox for a nightly run. TestCafe can add Safari (WebKit). |
| Viewports | desktop **1280 × 800** (default), tablet **700 × 1000**, phone **390 × 844**. A case that names no viewport runs at desktop size. |
| Clean state | Not needed: the suite creates its own users and data. `make reset` in the database repo is never part of a run. |

**Never run the suite against prod.** prod (GCP project `runlist-514701`, https://runlist-ui-894040023319.us-central1.run.app) is on the free tier and holds real data. The suite's setup must **refuse to start** unless the host of both `UI_URL` and `API_URL` is `localhost`, `127.0.0.1`, `music-ui`, `music-ui-prod` or `music-api`.

## 4. Principles

1. **Atomic cases.** One behavior per case, at most about six UI steps. A case that needs a state (five favorites, a full playlist, a public playlist) gets it from [setup through the API](#53-arranging-state-through-the-api), not from clicking through other screens.
2. **Log in fast.** Only the Login and Sign up cases use the forms. Every other case gets a fresh refresh token from `POST /auth/login` and hands it to the app ([Fast login](#54-fast-login)). Refresh tokens are **single use**: never replay a saved token or saved browser storage (TestCafe `Role`, a saved Selenium profile), because the API revokes the whole session when a token is used twice.
3. **Each case creates what it changes.** Cases that favorite, add, remove, rename or delete work on their own `fresh` user and playlists. Shared fixtures are read-only. The seed's data (`oscargm` and his 20 playlists) is never changed.
4. **Assert what a person sees.** Text, roles, accessible names, `aria-pressed`, `aria-current`, `aria-disabled`, the URL. **Never select by CSS class**: CSS Modules hash the class names, and they change with every build. See [Locators](#7-locators).
5. **Random content is asserted by shape.** Home, Songs and Discover show random picks. Assert the number of rows or cards, the columns, that nothing is "by you" where it shouldn't be, never which song or playlist appears. Use song **search** when a case needs a known song.
6. **No absolute counts on shared data.** The dev database holds what earlier runs and people left behind. Count only what belongs to the case's own users.
7. **Wait for conditions, never sleep.** Search waits 300 ms after the last keystroke; toasts stay 5 seconds (longer while hovered or focused); a cold dev server can take a few seconds on the first page. Use explicit waits on the expected text or URL.
8. **Clean up.** At the end of the run, `DELETE /me` (API) for every user the run created. It cascades to their playlists and favorites.
9. **Parallel runs.** Each case has its own browser session and users, so cases run in parallel, except those tagged `serial` (the rate-limit case, which blocks one IP for a minute).

## 5. Test data and fixtures

### 5.1 Placeholders

| Placeholder | Value |
|---|---|
| `{run}` | 6 random lowercase hex characters, new for each run, e.g. `a3f09c`. |
| `{pw}` | `Test-pass-{run}`: the password of every user the run creates. |
| `{ui}` | `UI_URL`. |
| `as X` | The browser is signed in as fixture user X through [fast login](#54-fast-login). |
| `anon` | The browser has no session. |
| `{missing_id}` | `999999999`: a playlist ID that doesn't exist. |
| `{missing}` | `missing-{run}`: a username that doesn't exist. |
| `{First}` | The first word of the user's display name, as the greeting and empty states use it. |

### 5.2 Users and playlists

Users are created with `POST /users` and their emails are `<username>@example.com`. Display names reuse the design's example people; the usernames are new for each run.

| Fixture | Username | Display name | Scope | Relations |
|---|---|---|---|---|
| `owner` | `t{run}.owner` | Ana García (country `MX`) | run | Owns the four fixture playlists below. Has `pl_public` as a favorite. |
| `fan` | `t{run}.fan` | Ben Carter | run | Has `pl_public` and `pl_fanned` as favorites. |
| `stranger` | `t{run}.stranger` | Kenji Watanabe (no country) | run | No relation to any fixture playlist. |
| `editor`, `viewer` | `t{run}.editor`, `t{run}.viewer` | Diego Ramos, Sofía López | run | Collaborators on `pl_shared` (API only; the UI has no collaborator screens). Only for `collab` cases. |
| `admin` | `APP_ADMIN_USERNAME` | (seed) | – | The seed's `oscargm`: owns 20 playlists, each over 20 songs; 6 of them are public because the seed's community listeners favorite them (DB-11), the other 14 private. Read-only, `seed` cases only. |
| `fresh` | `t{run}.f<n>` | Sofía López | case | A new user for one case. Most cases that change something use one. A second one in the same case, `fresh2`, is named Diego Ramos. |

| Fixture | Name | Owner | Songs | State |
|---|---|---|---|---|
| `pl_private` | `Hidden {run}` | owner | `{t1}` `{t2}` `{t3}` | Private: nobody has it as a favorite. Description `Not for sharing.` |
| `pl_public` | `Shown {run}` | owner | `{t1}` `{t2}` `{t3}` | Public: the owner and `fan` have it as a favorite. Description `Songs for the drive.` |
| `pl_fanned` | `Fanned {run}` | owner | `{t1}` `{t2}` | Public only through `fan`'s favorite (the owner hasn't favorited it). |
| `pl_empty` | `Empty {run}` | owner | none | Private. |
| `pl_shared` | `Shared {run}` | owner | `{t1}` | Private, with `editor` (editor) and `viewer` (viewer). `collab` cases only. |

### 5.3 Arranging state through the API

Cases ask for these states in their **Data** line; a helper builds each one with the API as the user named.

| Helper | API calls | Gives |
|---|---|---|
| `playlist(user, name, songs=[])` | `POST /playlists { name, track_ids }` | A private playlist. |
| `favorite(user, P)` / `unfavorite(user, P)` | `PUT` / `DELETE /me/following/playlists/{P}` | A favorite; your own playlist becomes public. |
| `five_favorites(user)` | `playlist` × 5 (`A {run}` … `E {run}`), `favorite` each | A user at 5 of 5. |
| `fill(user, P, n)` | `POST /playlists/{P}/tracks` with `n` IDs from `{t_many}` and the `ETag` | A playlist with `n` songs (`n` = 20 is **full**). |
| `twenty_playlists(user)` | `playlist` × 20 | A user at 20 of 20 (slow: `p3`). |
| `touch(user, P)` | `POST /playlists/{P}/tracks` with `{t5}` | Changes the playlist's version under an open page (stale cases). |
| `rename(user, P, name)` | `PATCH /playlists/{P}` | Changes the details under an open dialog. |

### 5.4 Fast login

1. `POST {API_URL}/auth/login` with the user's username and `{pw}` → `refresh_token`.
2. In the browser, open `{ui}/login` (any page of the app's origin will do).
3. Set `sessionStorage['runlist.refresh_token']` to the token.
4. Open the page the case starts on. On start the app exchanges the token for an access token and loads `GET /me`.

Each case does this with a **new** token. A case that reloads the page keeps working, because the app stores each new refresh token as it rotates.

### 5.5 Catalog (resolved once per run)

| Placeholder | How it's resolved | Value or check |
|---|---|---|
| `{t1}` … `{t5}` | `GET /artists/the-beatles/albums/abbey-road` → `album_id`; `GET /albums/{album_id}/tracks` → the first 5 tracks | `{t1}` *Come Together*, `{t2}` *Something*. Cases quote songs by these names. |
| `{t_many}` | `GET /tracks/random?limit=25` → 21 distinct `track_id` | For full playlists. |
| `{q_known}` | constant | `come together`: results include *Come Together* by The Beatles, album *Abbey Road*. |
| `{q_accent}` | constant | `jose jose`: results include songs by *José José*. |
| `{q_many}` | the first of `love`, `you`, `the` with `GET /tracks?q=…&limit=1` → `total` > 20 | A search with more than one page. |
| `{q_none}` | constant | `zzqx{run}`: no results. |

## 6. Roles and permissions

The UI has no admin screens and no collaborator screens in v1. Who can do what on each screen comes from the playlist's owner and visibility, and from favorites (BR-05, BR-12 to BR-15). The last column names the cases that check it.

| Capability | anon | signed in | owner | has it as a favorite | Cases |
|---|---|---|---|---|---|
| Home, Songs, Discover, `/me` | → Login | ✓ | | | UT-NAV-02 |
| Open a **public** playlist (link) | ✓, guest header | ✓ | ✓ | ✓ | UT-PL-03-H1, UT-PL-02-H1 |
| Open a **private** playlist | not found | not found | ✓ | (it's never private while someone has it) | UT-PL-02-N1, UT-PL-03-N1 |
| Open a profile | ✓ | ✓ | | | UT-PROF-02-H4 |
| Favorite / unfavorite (heart, Favorite button) | opens *Log in to favorite* | ✓ public | ✓ own, any visibility | ✓ unfavorite | UT-PL-03-U1, UT-FAV-* |
| **+ Add** on a playlist's song rows | – | ✓ (into their own playlists) | – (owner has ⋯) | ✓ | UT-PL-02-H2 |
| Copy link | ✓ (public) | ✓ (public) | public only; disabled with a reason when private | ✓ | UT-PL-04 |
| Visibility badge | "Playlist" | "Playlist" | "Public playlist · on your profile" / "… in n people's favorites" / "Private playlist · only you" | "Playlist" | UT-PL-01, UT-PL-02-H1 |
| Edit details, ⋯ (Delete), row ⋯ (Remove), "n / 20 songs" | – | – | ✓ | – | UT-PL-02-F1, UT-PL-03-F1 |
| New playlist (header, add menu) | – | ✓ below 20; disabled at 20 | | | UT-CRE-01-L1 |
| Empty favorite slots, "n of 5", Edit profile (disabled), Log out (phone) | – | own profile only | | | UT-PROF-01, UT-PROF-02-F1 |

**API roles the UI doesn't show.** Collaborators (`editor`, `viewer`) can open a private playlist through the API, so the UI shows it to them as a signed-in visitor would see it: badge "Playlist", no owner controls, and the playlist isn't in their add menu (Q-03 default). Account roles (`listener`, `curator`, `admin`) change nothing in the UI. See [UT-ROLE-01](#1113-api-roles).

## 7. Locators

Locate elements by **role and accessible name** (or label text), which the design requires anyway (WCAG 2.2 AA). These are stable across builds; CSS class names are not. Since build `aa6bc64` (2026-12-02), **text without a role or name** (badges, meta lines, counts, song cells, toasts) also carries a `data-testid`, for reading that text (test-ui-testcafe `docs/SELECTORS.md`); controls are still located by role and name ([Q-UT-04](#14-open-questions)).

| Element | Locator (role · accessible name, or label) |
|---|---|
| Login fields | label `Username or email`, label `Password`; button `Log in`; password toggle button `Show password` / `Hide password` |
| Sign-up fields | labels `Name`, `Username`, `Email`, `Password`, `Country (optional)` (a `<select>`); button `Create account` |
| Field error | the element named by the input's `aria-describedby` (the input has `aria-invalid="true"`) |
| Form banner | `role="alert"` inside the form |
| Header (signed in) | link `Runlist, Home`; `navigation` `Main` with links `Home`, `Songs`, `Discover`; button `New playlist`; button whose name starts with `Account menu` (it's `Account menu, {initials}` from the next build, D-17: match `/^Account menu/`) → `menu` with `menuitem` `My profile`, `Log out` |
| Header (signed out) | link `Runlist`; links `Log in`, `Sign up` |
| Tab bar (phone) | `navigation` `Tabs` with links `Home`, `Songs`, `Discover`, `Me`. The header nav and the tab bar are both in the DOM: scope a query to one of them and check it's displayed. Current link: `aria-current="page"`. |
| Home sections | headings `Your favorites`, `Songs for you`, `Playlists to discover`, `Your other playlists`; each grid is a `list` with the same name |
| Playlist card | `listitem` → link with the playlist name (its `title` is the full name); heart button `Favorite {name}` / `Remove {name} from favorites` with `aria-pressed` |
| Empty favorite slot | link `Empty favorite slot: find a playlist` |
| Song lists | `table` named `Songs for you`, `Random songs`, `Search results` or `Songs in {playlist}`; each song is a `row` |
| Add menu | button `Add {song} to a playlist` → `menu`; its label text `Add “{song}” to`; groups `Last used`, `All playlists (A–Z)`; `menuitem` per playlist (disabled ones have `aria-disabled="true"`) and `New playlist`; textbox `Filter playlists` |
| Songs search | `search` landmark; textbox `Search songs`; button `Clear search`; button `Shuffle`; the result count is `role="status"` |
| Playlist page | heading level 1 = the playlist name; link to the owner (their display name); buttons `Favorite` / `Favorited` (`aria-pressed`), `Copy link`, `Edit details`, `More for {playlist}` → `menuitem` `Edit details`, `Delete playlist`; per row `More for {song}` → `menuitem` `Remove from playlist` |
| Dialogs | `dialog` named by its title (`New playlist`, `Edit details`, `Your favorites are full`, `Log in to favorite playlists`); confirmations are `alertdialog` (`Delete {name}?`, `Discard this playlist?`, `Discard your changes?`, `Remove {name} from favorites?`). Close button `Close`. |
| Replace dialog | `radiogroup` `Favorite to replace`, one radio per favorite; buttons `Cancel`, `Replace` |
| Toast | the item inside the region named `Notification…` (Radix toast viewport); match its text. Its action is a button (`Undo`). |
| Disabled with a reason | `aria-disabled="true"` and a `title` with the reason (New playlist at 20, Copy link on a private playlist, Edit profile). These buttons stay focusable; clicking does nothing. `Create` and `Save` use the plain `disabled` attribute. |

## 8. Standard negative cases

The tables refer to these by code. Each flow lists the ones that apply.

| Code | Category | How to produce it | Expected |
|---|---|---|---|
| **U1** | signed out | Open a signed-in route with no session. | Redirect to `/login`; after logging in, back to that route with its query. |
| **U2** | signed out | A signed-out visitor uses an action that needs an account (favorite). | Dialog *Log in to favorite playlists* with `Sign up` and `Log in`. |
| **U3** | session ended | `sessionStorage['runlist.refresh_token']` = `bogus`, or a token already used, then reload. | The app ends the session and shows `/login`. |
| **U4** | signed in | A signed-in person opens `/login` or `/signup`. | Redirect to `/`. |
| **I1** | invalid | A field value that breaks a client rule (format, length). | The field's own message, `aria-invalid="true"`; nothing is sent. |
| **I2** | invalid | A value the API refuses (taken username, wrong password). | The design's message, on the field or in the banner. |
| **I3** | invalid | Markup or special characters as input (`<img src=x onerror=alert(1)>`, `%_'"`). | Shown as plain text; no script runs; no crash. |
| **E1** | empty | Submit with required fields empty. | One message per empty field; focus on the first one. |
| **E2** | empty | Required text that is only spaces. | Treated as empty (button disabled, or the field's message). |
| **E3** | empty | A list with nothing in it (no playlists, no favorites, no results). | The empty state's text and its one action. |
| **N1** | not found | A playlist ID or username that doesn't exist, or a deleted playlist. | The screen's not-found state. |
| **N2** | not found | A private playlist that isn't the viewer's. | The same not-found state as N1 (nothing says it exists). |
| **F1** | role | A person without the role opens the screen. | The control isn't there (owner controls), or is disabled with its reason. |
| **L1** | limit | At a limit before acting (5 favorites, 20 songs, 20 playlists). | The UI shows the limit before the API is called (disabled, "Full", Replace dialog). |
| **L2** | limit | The limit is reached behind the UI's back (API call from another "tab"). | The API's refusal is turned into the same message or dialog. |
| **P1** | stale | The playlist changes through the API while the page is open. | The design's recovery: silent retry (add), or reload and tell (remove, edit). |
| **R1** | failure | The request fails (network blocked: status 0). | The section's or the action's error with `Try again` or an error toast; the rest of the page works. |
| **R2** | failure | The API answers with a 5xx (mocked). | Same as R1. `mock` tag. |

**Signed-out cases for public screens** (S7, S8) are their own flows (UT-PL-03, UT-PROF-02-H4), because there the visitor gets the page, not a redirect.

## 9. IDs, tags and priorities

**IDs.** Each flow has an ID `UT-<AREA>-<NN>`, and each case appends its [category](#8-standard-negative-cases) letter and a number: `UT-SONG-02-H1` is the first happy path of song search, `UT-SONG-02-E1` its first empty case. Letters: **H** happy, **U** signed out or session, **I** invalid, **E** empty, **N** not found, **F** role, **L** limit, **P** stale, **R** failure. Numbers count the flow's cases in order; they don't repeat the standard code. IDs are stable: add new ones, never renumber. Start every test's name with its ID.

Areas: `AUTH` login, logout and session · `SIGN` sign up · `NAV` header, tabs and routes · `HOME` · `SONG` songs and search · `ADD` add to playlist · `CRE` create playlist · `DISC` discover · `PL` playlist page · `EDIT` edit details · `FAV` favorites · `PROF` profile · `ROLE` API roles · `RESP` phone and tablet · `A11Y` accessibility smoke · `X` cross-cutting.

**Tags** (pytest markers, JUnit `@Tag`, TestCafe `meta`):

| Tag | Meaning |
|---|---|
| `happy`, `unauth`, `invalid`, `empty`, `notfound`, `role`, `limit`, `stale`, `failure` | The category, from the letter. |
| `p1`, `p2`, `p3` | Priority (below). |
| the area in lower case | For running one area. |
| `phone`, `tablet` | Runs at that viewport. |
| `intercept` | Blocks a request with the browser's DevTools (Chrome). Skipped on other browsers. |
| `mock` | Answers a request with a mocked response (TestCafe `RequestMock`, Selenium Java `NetworkInterceptor`). Skipped where the client can't mock. |
| `prodimage` | Needs the production image (`make up-prod`, port 8082). |
| `seed` | Reads the seed's admin account (needs `APP_ADMIN_*`). Never writes. |
| `collab` | Needs the `editor` / `viewer` fixtures. |
| `serial` | Don't run in parallel with anything else. |

**Priorities**

| Priority | Which cases | When to run |
|---|---|---|
| **p1** (smoke) | Every `H1`. | Every UI build. |
| **p2** | Every other case unless marked. | Every UI build. |
| **p3** | `L` cases, `P` cases, `mock`, `prodimage`, `collab`, `seed`, `A11Y`, and cases marked **(P3)**: slow, many requests or special setup. | Nightly, or before pushing to `main` (which deploys to prod). |

## 10. Flow inventory

| ID | Flow | Screen | Who | Design |
|---|---|---|---|---|
| UT-AUTH-01 | Log in | S1 | anon | F1, US-02, D-01, D-11 |
| UT-AUTH-02 | Log out | Header, S8 (phone) | signed in | D-11 |
| UT-AUTH-03 | Session: reload, new tab, ended session | all | signed in | D-11 |
| UT-SIGN-01 | Sign up | S2 | anon | F1, US-01 |
| UT-NAV-01 | Header navigation | Header | signed in | Navigation |
| UT-NAV-02 | Signed-in routes when signed out | `/`, `/songs`, `/discover`, `/me` | anon | Information architecture |
| UT-NAV-03 | Public routes when signed out | `/playlists/{id}`, `/u/{username}` | anon | Information architecture |
| UT-NAV-04 | Unknown route | `*` | anyone | – |
| UT-NAV-05 | A new build under an open tab | all | anyone | Implementation notes |
| UT-HOME-01 | Greeting and sections | S3 | signed in | US-03, US-04 |
| UT-HOME-02 | Your favorites shelf | S3 | signed in | BR-04, BR-06, D-04 |
| UT-HOME-03 | Songs for you | S3 | signed in | BR-08, US-04 |
| UT-HOME-04 | Playlists to discover | S3 | signed in | BR-07 |
| UT-HOME-05 | Your other playlists | S3 | owner | BR-02, BR-12 |
| UT-SONG-01 | Random songs | S4 | signed in | BR-01, US-04 |
| UT-SONG-02 | Search songs | S4 | signed in | F7, D-08, US-17 |
| UT-ADD-01 | Add a song to a playlist | Add menu (S3, S4, S7) | signed in | F2, BR-03, BR-09, BR-11, US-05, US-06 |
| UT-CRE-01 | Create a playlist from the header | S5 | signed in | F3, BR-02, BR-10, US-07, US-09 |
| UT-CRE-02 | Create a playlist from the add menu | S5 | signed in | F3, US-08 |
| UT-DISC-01 | Discover playlists | S6 | signed in | BR-07, D-12, US-10 |
| UT-PL-01 | Playlist page as its owner | S7 | owner | BR-12, BR-03, US-13, US-19 |
| UT-PL-02 | Playlist page as a signed-in visitor | S7 | signed in | US-13 |
| UT-PL-03 | Playlist page signed out | S7 | anon | US-13 |
| UT-PL-04 | Copy link | S7 | anyone | F5, BR-14, US-14 |
| UT-PL-05 | Remove a song | S7 | owner | F6, US-15 |
| UT-PL-06 | Delete a playlist | S7 | owner | F6, US-15, Q-09 |
| UT-EDIT-01 | Edit details | S7 dialog | owner | F8, D-09, BR-15, US-18 |
| UT-FAV-01 | Favorite your own playlist | S7, cards | owner | F4, BR-12, D-06, US-11, US-19 |
| UT-FAV-02 | Unfavorite your own playlist | S7, cards | owner | F4, BR-12, D-10 |
| UT-FAV-03 | Favorite someone else's playlist | S6, S7, S8 | signed in | F4, BR-05, US-11 |
| UT-FAV-04 | Unfavorite someone else's playlist | S3, S7 | has it as a favorite | F4, D-10 |
| UT-FAV-05 | Last favorite | S7 | the only person who has it | BR-13, US-20 |
| UT-FAV-06 | Replace a favorite (sixth) | S6, S7 dialog | at 5 of 5 | F4, BR-04, D-07, US-12 |
| UT-PROF-01 | My profile | S8 | signed in | BR-06, D-05, US-16 |
| UT-PROF-02 | Someone else's profile | S8 | anyone | BR-06, D-05, US-16 |
| UT-ROLE-01 | Collaborators and account roles | S7, header | editor, viewer, admin | API roles |
| UT-RESP-01 | Phone layout | all | signed in | Responsive behavior |
| UT-RESP-02 | Tablet layout | all | signed in | Responsive behavior |
| UT-A11Y-01 | Accessibility smoke | all | anyone | Accessibility |

39 flows, about 250 cases.

---

## 11. Test cases by flow

Each flow starts with **Who** (the signed-in fixture, or anon), **Start** (the first page), **Data** and, if needed, the viewport. In the tables, **Steps** shows only what the case does after the start, and **Expect** what must be true at the end.

### 11.1 Login

#### UT-AUTH-01 Log in

Who: anon · Start: `/login` · Data: `fresh` (created through the API, not logged in) · Covers: F1, US-02, D-01

| ID | Case | Steps | Expect |
|---|---|---|---|
| H1 | Log in with the username | Fill `Username or email` = username, `Password` = `{pw}` → `Log in` | URL `/`. Heading `Good morning, Sofía` (or afternoon/evening). Header shows `Account menu`. |
| H2 | Log in with the email | `Username or email` = `<username>@example.com` | URL `/`, signed in. |
| H3 | Enter submits | Fill both → press Enter in `Password` | URL `/`. |
| H4 | Back to where you were going | anon opens `/songs?q=come+together` → redirected to `/login` → log in | URL `/songs?q=come+together`, search box shows `come together`. |
| H5 | Show and hide the password | Type `{pw}` → `Show password` → `Hide password` | The input's `type` is `text` after the first click and `password` after the second. |
| H6 | Link to sign up | `Create an account →` | URL `/signup`, heading `Create your account`. |
| I1 | Wrong password | Password `wrong-{run}` | Banner (`role="alert"`): `That username and password don't match. Check them and try again.` URL stays `/login`. The button reads `Log in` again and the fields are editable. |
| I2 | Unknown user | Username `{missing}` | The same banner text as I1, word for word (AUTH-17). |
| I3 | Username field doesn't auto-capitalize | Inspect `Username or email` | `autocapitalize="none"`, `autocorrect="off"`, `spellcheck="false"` (P3). |
| E1 | Both empty | `Log in` | Under the fields: `Enter your username or email.` and `Enter your password.` Focus is on `Username or email`. No banner. |
| E2 | Username only spaces | Username `   `, password `{pw}` | `Enter your username or email.` |
| E3 | Password empty | Username filled, password empty | `Enter your password.` only. |
| U1 | Already signed in | as fresh, open `/login` | Redirect to `/`. |
| R1 | API unreachable (`intercept`) | Block `*/api/v1/auth/login*` → submit | Banner `Can't reach Runlist right now.` with a `Try again` button. Unblock → `Try again` → URL `/`. |
| L1 | Rate limit (`prodimage`, `serial`, P3) | On `http://localhost:8082/login`, submit a wrong password 21 times quickly | The 21st or an earlier submit shows a banner that isn't the wrong-password message (nginx `429`). Today the text is `Request failed with status 429` (see [Q-UT-01](#14-open-questions)). Wait 60 s before other `prodimage` cases. |

#### UT-AUTH-02 Log out

Who: fresh · Start: `/`

| ID | Case | Steps | Expect |
|---|---|---|---|
| H1 | Log out from the account menu | `Account menu` → `Log out` | URL `/login`. `sessionStorage['runlist.refresh_token']` is gone. |
| H2 | The account menu says who you are | `Account menu` | The menu shows the display name and `@{username}`. |
| H3 | Back after logging out | H1, then browser Back | URL `/login` (the signed-in page doesn't come back). |
| H4 | Log out on a phone (`phone`) | Tab `Me` → `Log out` | URL `/login`. |
| U1 | The old session can't be used | Keep the refresh token before H1 → after logout, set it again → reload `/` | `/login` (the API revoked it). |

#### UT-AUTH-03 Session

Who: fresh · Start: `/songs` · Covers: D-11

| ID | Case | Steps | Expect |
|---|---|---|---|
| H1 | Reload keeps you signed in | Reload | Still `/songs`, signed in (header `Account menu`). |
| H2 | No tokens in localStorage | After login (through the form) | `localStorage` has no key containing `token`. `sessionStorage` has `runlist.refresh_token` only. |
| U1 | A new tab starts signed out | Open a new tab (WebDriver new window) at `{ui}/` | That tab shows `/login`; the first tab is still signed in. |
| U2 | Ended session (U3) | Set `sessionStorage['runlist.refresh_token']` = `bogus` → reload | `/login`. |
| U3 | Session ends while you work | On `/songs`, revoke the session via `POST /auth/logout` with the current refresh token (read from `sessionStorage`) → reload | `/login`, and after logging in again, back to `/songs`. |
| R1 | Session check fails (`intercept`) | Block `*/api/v1/me` → reload | `We couldn't check your session.` with `Try again`. Unblock → `Try again` → `/songs` loads. |

### 11.2 Sign up

#### UT-SIGN-01 Sign up

Who: anon · Start: `/signup` · Data: values with `{run}` (username `t{run}.s<n>`, email `t{run}.s<n>@example.com`) · Covers: F1, US-01

| ID | Case | Steps | Expect |
|---|---|---|---|
| H1 | Sign up with every field | Name `Sofía López`, Username `t{run}.s1`, Email, Password `{pw}`, Country `Mexico` → `Create account` | URL `/`, heading `Good …, Sofía`. Later, `/u/t{run}.s1` shows `@t{run}.s1 · Mexico`. |
| H2 | Country is optional | As H1 without a country | URL `/`. |
| H3 | Username suggested from the name | Type Name `Sofía López` | Username = `sofia.lopez` (lower case, no accents, dots for spaces). |
| H4 | An edited username stays | Type a name → edit Username → change Name | Username keeps the edited value. |
| H5 | Countries load | Open the `Country (optional)` list | First option `Choose a country`, then countries (more than 100), including `Mexico`. |
| H6 | Link to log in | `Log in →` | URL `/login`. |
| I1 | Username format, on blur | Username `Ab` → Tab | `Use 3–30 characters: a–z, 0–9, dots and underscores.` |
| I2 | Username can't exceed 30 | Type 35 characters | The field holds 30. |
| I3 | Email format, on blur | Email `sofia@` → Tab | `Enter an email address like name@example.com.` |
| I4 | Short password, on blur | `short` → Tab | `Use at least 8 characters.` |
| I5 | Long password, on blur | 73 ASCII characters → Tab | `Use at most 72 characters.` |
| I6 | Username taken | Username = `owner`'s username, other fields valid → submit | Under Username: `That username is taken. Try t{run}.owner2.` URL stays `/signup`. |
| I7 | Email taken | Email = `owner`'s email | Under Email: `An account with this email exists. Log in instead?`, where `Log in instead?` links to `/login`. |
| I8 | Markup in the name (I3) | Name `<b>Bold</b> {run}`, valid rest | Signed in; the greeting shows `<b>Bold</b>` as literal text. |
| E1 | Submit an empty form | `Create account` | Messages under Name (`Enter your name.`), Username, Email and Password; focus on `Name`. |
| E2 | Name only spaces | Name `   ` → Tab | `Enter your name.` |
| U1 | Already signed in | as fresh, open `/signup` | Redirect to `/`. |
| R1 | API unreachable on submit (`intercept`) | Block `*/api/v1/users` → submit a valid form | Banner `Can't reach the server. Check your connection.`; values kept. |
| R2 | Countries don't load (`intercept`, P3) | Block `*/api/v1/reference/countries*` → open `/signup` | The list has only `Choose a country`; a valid sign-up without a country still works. |

### 11.3 Navigation and routes

#### UT-NAV-01 Header navigation

Who: fresh · Start: `/`

| ID | Case | Steps | Expect |
|---|---|---|---|
| H1 | Nav links | In `Main`: `Songs`, `Discover`, `Home` | URLs `/songs`, `/discover`, `/`; the current link has `aria-current="page"`, the others don't. |
| H2 | Logo goes Home | From `/discover`, `Runlist, Home` | URL `/`. |
| H3 | My profile | `Account menu` → `My profile` | URL `/u/{username}`. |
| H4 | `/me` redirects | Open `/me` | URL `/u/{username}`. |
| H5 | Back and Forward | `/` → `Songs` → `Discover` → Back → Back → Forward | `/songs`, `/`, `/songs`; each screen renders its heading. |
| H6 | Skip link (P3) | Load `/`, press Tab once → Enter | `Skip to content` is the first focus; then focus is on `main`. |

#### UT-NAV-02 Signed-in routes when signed out

Who: anon · Data-driven over `/`, `/songs`, `/discover`, `/me`

| ID | Case | Steps | Expect |
|---|---|---|---|
| U1 | Redirect to Login | Open the route | URL `/login`. |
| H1 | Back to the route after login | U1, then log in as fresh through the form | URL is the route (for `/me`: `/u/{username}`). |

#### UT-NAV-03 Public routes when signed out

Who: anon

| ID | Case | Steps | Expect |
|---|---|---|---|
| H1 | Guest header on a public page | Open `/playlists/{pl_public}` | Header has `Runlist`, `Log in`, `Sign up`; no `Main` nav, no `New playlist`, no tab bar (also at phone width). |
| H2 | Guest header links | `Sign up` | URL `/signup`. |
| H3 | Logo goes to Login | `Runlist` | URL `/login`. |

#### UT-NAV-04 Unknown route

| ID | Case | Steps | Expect |
|---|---|---|---|
| N1 | Signed in | as fresh, open `/nothing-here` | `This page doesn't exist` · `Check the address, or start from Home.` · `Go to Home` → `/`. |
| N2 | Signed out | anon, open `/nothing-here` | The same page with the guest header; `Go to Home` → `/login`. |
| N3 | Deep unknown path | as fresh, `/playlists/1/extra` | The same not-found page. |

#### UT-NAV-05 A new build under an open tab

`prodimage`, `mock`, P3. After a deploy, a tab opened on the old build asks for code chunks that no longer exist; the app reloads once at the page being opened.

| ID | Case | Steps | Expect |
|---|---|---|---|
| H1 | Reload once and continue | as fresh on `/`. Mock the next request for `/assets/SongsPage-*.js` to answer `404` once → `Songs` | The page reloads by itself and shows `/songs` with its heading; still signed in. |
| N1 | No reload loop | Mock every `/assets/SongsPage-*.js` request to answer `404` → `Songs` | After one reload: `Something went wrong` · `Reload the page, or start from Home.` · `Go to Home`. No further reloads within 10 s. |

### 11.4 Home

#### UT-HOME-01 Greeting and sections

Who: fresh · Start: `/`

| ID | Case | Steps | Expect |
|---|---|---|---|
| H1 | Everything is there | – | Heading `Good morning, Sofía` / `Good afternoon, …` / `Good evening, …` (by the browser's local hour: before 12, before 18, after). Section headings in order: `Your favorites`, `Songs for you`, `Playlists to discover`, `Your other playlists`. |

#### UT-HOME-02 Your favorites

Who: fresh · Start: `/` · Data: per case

| ID | Case | Steps | Expect |
|---|---|---|---|
| H1 | Favorites A–Z, then empty slots | Data: own playlist `Zulu {run}` favorited, `pl_public` favorited | Count `2 of 5 · public, A–Z`. Cards in order `Shown {run}`, `Zulu {run}`; metas `by Ana García · 3 songs` and `by you · 0 songs`. Then 3 links `Empty favorite slot: find a playlist`. Both hearts `aria-pressed="true"`. |
| H2 | An empty slot goes to Discover | Data: none. Click an empty slot | URL `/discover`. |
| H3 | Unfavorite from the shelf | Data: `pl_public` favorited. Heart `Remove Shown {run} from favorites` | Toast `Removed Shown {run} from favorites` with `Undo`; count `0 of 5`; 5 empty slots. |
| E1 | New user | Data: none | Count `0 of 5 · public, A–Z`, the note `Favorite up to 5 playlists. They're public and appear on your profile.`, 5 empty slots. |
| R1 | Favorites fail (`intercept`) | Block `*/api/v1/me/following/playlists*` → reload | In that section only: `Couldn't load this.` with `Try again`. `Songs for you` still has 6 rows. |

#### UT-HOME-03 Songs for you

Who: fresh · Start: `/`

| ID | Case | Steps | Expect |
|---|---|---|---|
| H1 | Six random songs | – | Table `Songs for you` has 6 rows; each has a title, artist, album, a time like `3:05`, and a button `Add {title} to a playlist`. |
| H2 | Shuffle | Note the 6 titles → `Shuffle` | Still 6 rows; the set of titles differs (retry once if equal: the sample is random). |
| H3 | See all | `See all →` in the section | URL `/songs`. |
| R1 | Random songs fail (`intercept`) | Block `*/api/v1/tracks/random*` → reload | `Couldn't load this.` with `Try again` in this section; the other sections render. |

#### UT-HOME-04 Playlists to discover

Who: fresh · Start: `/` · Data: `pl_public` exists (another person's public playlist)

| ID | Case | Steps | Expect |
|---|---|---|---|
| H1 | Other people's public playlists | – | List `Playlists to discover` has 1 to 4 cards; no meta starts with `by you`; no card is one of my favorites. |
| H2 | See all | `See all →` | URL `/discover`. |
| H3 | Open one | Click a card's link | URL `/playlists/{id}`; its heading is the card's name. |
| E1 | Nothing left to discover (`mock`) | Mock `*/api/v1/playlists/random*` → `{"items":[],"limit":4,"offset":0,"total":0}` | `You've favorited everything we found` · `Check back later.` |
| R1 | Fails (`intercept`) | Block `*/api/v1/playlists/random*` → reload | `Couldn't load this.` with `Try again` in this section only. |

#### UT-HOME-05 Your other playlists

Who: fresh · Start: `/` · Covers: BR-02, BR-12

| ID | Case | Steps | Expect |
|---|---|---|---|
| H1 | Non-favorites, newest first | Data: playlists `First {run}`, then `Second {run}`, then `Third {run}` (favorited) | Count `3 of 20`; cards `Second {run}`, `First {run}` in that order; `Third {run}` isn't here (it's under favorites). The note `Private unless someone has them as a favorite. Favorite one to make it public.` |
| H2 | Public because someone else has it | Data: playlist `Liked {run}` (2 songs) favorited by `fan` only | Card meta `2 songs · Public · 1 favorite`. |
| H3 | Open one | Click `First {run}` | URL `/playlists/{id}`. |
| E1 | No other playlists | Data: none | `No other playlists` · `Make one with New playlist.` and a `New playlist` button that opens the dialog `New playlist`. |
| R1 | Fails (`intercept`) | Block `*/api/v1/me/playlists*` → reload | `Couldn't load this.` with `Try again` in this section only. |

### 11.5 Songs

#### UT-SONG-01 Random songs

Who: fresh · Start: `/songs` · Covers: BR-01, US-04

| ID | Case | Steps | Expect |
|---|---|---|---|
| H1 | Twenty random songs | – | Heading `Songs`; text `A random handful from the catalog. Search, or shuffle for more.`; table `Random songs` with column headers `#`, `Title`, `Artist`, `Album`, `Time` and 20 rows numbered 1–20, each with `Add …`. |
| H2 | Load more | `Load 20 more` | 40 rows, numbered 1–40. |
| H3 | Shuffle | Note the titles → `Shuffle` | 20 rows; a different set (retry once if equal); URL `/songs`. |
| R1 | Fails (`intercept`) | Block `*/api/v1/tracks/random*` → reload | `Couldn't load songs.` with `Try again`. Unblock → `Try again` → 20 rows. |

#### UT-SONG-02 Search songs

Who: fresh · Start: `/songs` · Covers: F7, D-08, US-17

| ID | Case | Steps | Expect |
|---|---|---|---|
| H1 | Search as you type | Type `{q_known}` into `Search songs` | Within 2 s: URL `/songs?q=come+together`; status `N songs match “come together”` (N ≥ 1; `1 song matches` when N = 1); table `Search results` has a row `Come Together` · `The Beatles` · `Abbey Road`. |
| H2 | Accents and case don't matter | Type `{q_accent}` | A row with artist `José José`. |
| H3 | Enter searches at once | Type `{q_known}` → Enter | Results without waiting for the pause. |
| H4 | Clear with ✕ | After H1, `Clear search` | Box empty and focused; URL `/songs`; table `Random songs` with 20 rows. |
| H5 | Clear with Esc | After H1, press Esc in the box | Same as H4. |
| H6 | Back and Forward | After H1, browser Back → Forward | Back: URL `/songs`, empty box, random list. Forward: the search and results again. |
| H7 | Deep link | Open `/songs?q=daft+punk` | Box shows `daft punk`; results by `Daft Punk`. |
| H8 | Load more results | Search `{q_many}` → `Load more results` | 40 rows; the button stays while more remain. |
| H9 | Shuffle ends a search | After H1, `Shuffle` | Box empty, URL `/songs`, random list. |
| H10 | Add from results | After H1, `Add Come Together to a playlist` | The add menu opens (UT-ADD-01). |
| E1 | One character | Type `a` | No search: URL `/songs`, random list stays, no result status. |
| E2 | Only spaces | Type `   ` → Enter | Same as E1. |
| N1 | No results | Type `{q_none}` | `No songs match “zzqx{run}”` · `Check the spelling, or try an artist or album name.` · `Clear search` button → random list. |
| I1 | Special characters (I3) | Type `%_'"<b>x</b>` | No crash: either results or the no-results state; the query appears as literal text. |
| R1 | Search fails (`intercept`) | Block `*/api/v1/tracks?q=*` → type `{q_known}` | `Search isn't working right now.` with `Try again`. |

### 11.6 Add to playlist

#### UT-ADD-01 Add a song to a playlist

Who: fresh · Start: `/songs?q=come+together` · Data: per case (default: playlists `Alpha {run}` and `Beta {run}`, empty) · Covers: F2, BR-03, BR-09, BR-11, US-05, US-06

"Open the menu" = click `Add Come Together to a playlist` on the *Come Together* / *The Beatles* row.

| ID | Case | Steps | Expect |
|---|---|---|---|
| H1 | Add to a playlist | Open the menu → `Beta {run}` | Menu closes. Toast `Added “Come Together” to Beta {run}` with `Undo`. `/playlists/{Beta}` lists *Come Together*. |
| H2 | What the menu shows | Open the menu | Label `Add “Come Together” to`; group `All playlists (A–Z)` with `Alpha {run}` `0/20`, `Beta {run}` `0/20`; then `New playlist`. No `Last used` group (nothing added yet). |
| H3 | Already added | After H1, open the menu again | `Beta {run}` shows `✓ Added` and is disabled. |
| H4 | Last used first | After adding any song to `Beta {run}` (API), open the menu | Group `Last used` with `Beta {run}`, and `Beta {run}` also in the A–Z group. |
| H5 | A–Z ignores case and accents | Data: `zeta {run}`, `Álbum {run}`, `beta {run}` | A–Z order: `Álbum {run}`, `beta {run}`, `zeta {run}`. |
| H6 | Undo | H1 → `Undo` in the toast within 5 s | Toast `Removed “Come Together” from Beta {run}`; the playlist has 0 songs. |
| H7 | Filter with 8 or more playlists | Data: 8 playlists → open the menu → type `beta` | `Filter playlists` has focus on open; only matching playlists remain; `Last used` is hidden while filtering. |
| H8 | Keyboard (P3) | Tab to `Add Come Together…` → Enter → ArrowDown → Enter | A playlist is picked (toast). Esc on an open menu closes it and focus returns to the `Add` button. |
| H9 | From Home | Start `/`; on a `Songs for you` row, `Add …` → `Alpha {run}` | Toast `Added “{title}” to Alpha {run}`. |
| E1 | No playlists yet | Data: none → open the menu | `You don't have a playlist yet.` and `New playlist`. |
| E2 | Filter matches nothing | Data: 8 playlists → type `zzz` | `No playlists match “zzz”.` |
| L1 | Full playlist | Data: `fill(Alpha, 20)` → open the menu | `Alpha {run}` shows `Full` and is disabled. |
| L2 | Full behind the menu (P3) | Data: `fill(Alpha, 19)`. Open the menu (`19/20`). Add one song to Alpha through the API → pick `Alpha {run}` | Error toast `Alpha {run} is full (20 songs). Remove a song or pick another playlist.` Alpha still has 20 songs. |
| P1 | Playlist changed meanwhile (P3) | Data: Alpha with `{t2}`. Open the menu. `touch(Alpha)` → pick `Alpha {run}` | Toast `Added “Come Together” to Alpha {run}` (silent retry); Alpha has 3 songs. |
| R1 | Menu list fails (`intercept`) | Block `*/api/v1/me/playlists*` → open the menu | `Couldn't load your playlists.` with `Try again`. |
| R2 | Add fails (`intercept`) | Open the menu; block `*/api/v1/playlists/*/tracks*` → `Alpha {run}` | Error toast `Couldn't add “Come Together” to Alpha {run}. Can't reach the server. Check your connection.` Reopen: `Alpha {run}` shows `0/20`. |

### 11.7 Create playlist

#### UT-CRE-01 Create a playlist from the header

Who: fresh · Start: `/` · Covers: F3, BR-02, BR-10, US-07, US-09

| ID | Case | Steps | Expect |
|---|---|---|---|
| H1 | Create with name and description | `New playlist` → Name `Sunday {run}`, Description `Coffee and vinyl.` → `Create` | Toast `Created Sunday {run}`. URL `/playlists/{id}`: heading `Sunday {run}`, description shown, badge `Private playlist · only you`, `No songs yet`. |
| H2 | Name only | Name `Bare {run}` → `Create` | Created; no description on the page. |
| H3 | The dialog on open | `New playlist` | Dialog `New playlist`; focus in `Name`; `Create` disabled; note `Private: only you can see it. Favorite it to make it public. You have 0 of 20 playlists.` |
| H4 | Counters | Type `Sunday Morning` | Counter `14/120`. Description counter `0/2000`. |
| H5 | Cancel an empty form | `Cancel` | Dialog closes, no confirmation. |
| H6 | Keep editing | Type a name → Esc | Alertdialog `Discard this playlist?` · `What you typed will be lost.` → `Keep editing` → the dialog is back with the text. |
| H7 | Discard | Type a name → `Close` (✕) → `Discard` | Dialog closes; Home's count stays `0 of 20`. |
| E1 | Name required | Leave Name empty | `Create` disabled. |
| E2 | Name only spaces | Name `   ` | `Create` disabled. |
| I1 | Name max length | Type 130 characters | The field holds 120; counter `120/120`. |
| I2 | Markup in the name (I3) | Name `<img src=x onerror=alert(1)> {run}` → `Create` | The heading shows the text literally; no alert dialog. |
| L1 | At 20 playlists | Data: `twenty_playlists` (or `seed`: as `admin`) | `New playlist` has `aria-disabled="true"` and the title `You have 20 playlists, the most allowed. Delete one to make a new one.` Clicking it opens nothing. Home shows `20 of 20`. |
| L2 | 20th made elsewhere (P3) | Data: 19 playlists. Open the dialog, then create one through the API → Name `Late {run}` → `Create` | In the dialog: `You have 20 playlists, the most allowed. Delete one to make a new one.` Nothing created. |
| R1 | Create fails (`intercept`) | Name `X {run}`; block `*/api/v1/playlists` → `Create` | In the dialog: `Can't reach the server. Check your connection.`; the dialog stays open with the values. |

#### UT-CRE-02 Create a playlist from the add menu

Who: fresh · Start: `/songs?q=come+together` · Covers: F3, US-08

| ID | Case | Steps | Expect |
|---|---|---|---|
| H1 | Create with the song in it | `Add Come Together to a playlist` → `New playlist` → Name `Road {run}` → `Create` | The dialog said `“Come Together” will be the first song.` Toast `Created Road {run} and added “Come Together”`. URL still `/songs?q=come+together`. `/playlists/{Road}` has 1 song, *Come Together*. |
| H2 | Cancel creates nothing | Open the menu → `New playlist` → `Cancel` | No dialog; reopening the menu shows `You don't have a playlist yet.` |
| L1 | At 20 playlists (P3) | Data: `twenty_playlists` → open the menu → `New playlist` | Error toast `You have 20 playlists, the most allowed. Delete one to make a new one.`; no dialog. |

### 11.8 Discover

#### UT-DISC-01 Discover playlists

Who: fresh · Start: `/discover` · Data: `pl_public` exists · Covers: BR-07, D-12, US-10

| ID | Case | Steps | Expect |
|---|---|---|---|
| H1 | The grid | – | Heading `Discover playlists`; `Public playlists from other people. Your favorites: 0 of 5`; list `Playlists` with 1 to 12 cards; none `by you`. |
| H2 | Open a card | Click a card's link | URL `/playlists/{id}`. |
| H3 | Favorite from a card | Heart `Favorite {name}` on any card | `aria-pressed="true"`; toast `Added {name} to favorites · 1 of 5`; header text `Your favorites: 1 of 5`; the card stays. |
| H4 | Shuffle | `Shuffle` | The grid reloads (1 to 12 cards). |
| H5 | Load more (P3) | Data: at least 13 public playlists by others (three helper users, each `five_favorites` of their own) → `Load more` | More cards; no card appears twice. |
| H6 | Excludes what I favorited | Data: fresh has `pl_public` as a favorite → `Shuffle` 3 times | `Shown {run}` never appears. |
| E1 | Nothing to discover (`mock`) | Mock `*/api/v1/playlists/random*` → no items | `You've favorited everything we found` · `Check back later for new playlists.` |
| N1 | Became private before the click (`mock`, P3) | Mock random to return `pl_X` (a fixture whose last favorite is removed through the API after the page loads) → its heart | Toast `That playlist is no longer public.`; the card is gone. |
| L1 | At 5 favorites | Data: `five_favorites` → heart on any card | Dialog `Your favorites are full` (UT-FAV-06). |
| R1 | Fails (`intercept`) | Block `*/api/v1/playlists/random*` → reload | `Couldn't load playlists.` with `Try again`. |

### 11.9 Playlist page

#### UT-PL-01 As its owner

Who: owner (read-only cases) or fresh · Start: `/playlists/{id}` · Covers: BR-12, BR-03, US-13, US-19

| ID | Case | Steps | Expect |
|---|---|---|---|
| H1 | Private playlist | as owner, `pl_private` | Badge `Private playlist · only you`. Heading `Hidden {run}`; owner link `Ana García` → `/u/t{run}.owner`; `Not for sharing.`; meta `3 songs · N min · 0 favorites`. Buttons `Favorite` (`aria-pressed="false"`), `Copy link` (`aria-disabled`), `Edit details`, `More for Hidden {run}`. Hint `Private playlists can't be shared. Favorite it to make it public.` Rows with `More for {song}`. Footer `3 / 20 songs`. |
| H2 | Public, on my profile | as owner, `pl_public` | Badge `Public playlist · on your profile`; `Favorited` pressed; `Copy link` enabled; no private hint; meta ends `· n favorites` with n ≥ 2 (other cases favorite `pl_public` too). |
| H3 | Public through someone else | as owner, `pl_fanned` | Badge `Public playlist · in 1 person's favorites`; `Favorite` not pressed. |
| E1 | No songs | as owner, `pl_empty` | `No songs yet` · `Add songs from Home or the Songs screen.` · `Find songs` → `/songs`. No `n / 20` footer. |
| L1 | Full | fresh with `fill(P, 20)` | Footer `20 / 20 songs` and `Full`. |
| L2 | Seed playlist over the limit (`seed`, P3) | as `admin`, open any of his playlists (from Home) | Footer `{n} / 20 songs` with n > 20 and `Full`. Over 100 songs: `… and {n−100} more songs` after the list. |

#### UT-PL-02 As a signed-in visitor

Who: stranger · Start: `/playlists/{pl_public}` · Covers: US-13

| ID | Case | Steps | Expect |
|---|---|---|---|
| H1 | What a visitor sees | – | Badge `Playlist`; heading, owner link, description, meta `3 songs · N min · n favorites` (n ≥ 2); `Favorite`, `Copy link` (enabled). |
| H2 | Add a song from someone else's playlist | Data: stranger owns `Mine {run}` (API) → on row *Come Together*, `Add Come Together to a playlist` → `Mine {run}` | Toast `Added “Come Together” to Mine {run}`. `pl_public` still has 3 songs. |
| H3 | Owner link | Click `Ana García` | URL `/u/t{run}.owner`. |
| F1 | No owner controls | – | No `Edit details`, no `More for Shown {run}`, no `More for {song}` on rows, no `n / 20 songs` footer. |
| N1 | Someone else's private playlist (N2) | Open `/playlists/{pl_private}` | `We can't find this playlist` · `It may have been deleted or made private.` · `Go to Home`. |
| N2 | Doesn't exist | Open `/playlists/{missing_id}` | The same not-found state. |
| N3 | Deleted | Data: fresh playlist deleted through the API → open its URL | The same not-found state. |
| N4 | Not a number | Open `/playlists/abc` | Today: `Couldn't load this playlist.` with `Try again` (the API answers `400`, not `404`). See [Q-UT-02](#14-open-questions). |
| R1 | Songs fail (`intercept`) | Block `*/api/v1/playlists/*/tracks*` → reload | Header details render; under them `Couldn't load the songs.` with `Try again`. |

#### UT-PL-03 Signed out

Who: anon · Start: `/playlists/{pl_public}`

| ID | Case | Steps | Expect |
|---|---|---|---|
| H1 | A shared link works | – | Guest header; badge `Playlist`; heading `Shown {run}`; 3 rows; `Favorite`, `Copy link`. |
| F1 | No signed-in actions | – | No `Add …` on rows; no owner controls. |
| U1 | Favorite asks to log in (U2) | `Favorite` | Dialog `Log in to favorite playlists` · `Favorites appear on your profile. You can keep up to 5.` · `Sign up`, `Log in`. |
| U2 | Log in comes back here | U1 → `Log in` → log in as fresh through the form | URL `/playlists/{pl_public}`, signed in; `Favorite` not pressed (logging in didn't favorite). |
| U3 | Close the dialog | U1 → Esc | Dialog closes; nothing changed. |
| N1 | Private (N2) | Open `/playlists/{pl_private}` | `We can't find this playlist` · `It may have been deleted or made private.` No `Go to Home` button. |

#### UT-PL-04 Copy link

Grant the browser clipboard permission where possible (Chrome DevTools `Browser.grantPermissions` with `clipboardReadWrite`, `clipboardSanitizedWrite`). Without it the app falls back to showing the link.

| ID | Case | Steps | Expect |
|---|---|---|---|
| H1 | Copy a public playlist's link | as stranger on `pl_public` → `Copy link` | Toast `Link copied`, and the clipboard holds `{ui}/playlists/{pl_public}`. Without clipboard access: toast `Copy this link: {ui}/playlists/{pl_public}`. |
| H2 | The link works signed out | Open the copied URL in a new session | UT-PL-03-H1. |
| F1 | Private can't be shared | as owner on `pl_private` → `Copy link` | `aria-disabled="true"`, title `Private playlists can't be shared.`; no toast. |

#### UT-PL-05 Remove a song

Who: fresh with `P` = `List {run}` holding `{t1}` `{t2}` `{t3}` · Start: `/playlists/{P}` · Covers: F6, US-15

| ID | Case | Steps | Expect |
|---|---|---|---|
| H1 | Remove | `More for Something` → `Remove from playlist` | The row is gone; toast `Removed “Something”` with `Undo`; footer `2 / 20 songs`. |
| H2 | Undo | H1 → `Undo` | *Something* is back as row 2; footer `3 / 20 songs`. |
| H3 | Remove the last song | Data: P with 1 song → remove it | `No songs yet` with `Find songs`. |
| P1 | Changed meanwhile (P3) | `touch(P)` → remove *Something* | Error toast `This playlist changed. We've reloaded it.`; the list shows the current songs (4, including *Something*). |
| R1 | Fails (`intercept`) | Block `*/api/v1/playlists/*/tracks/*` → remove *Something* | Error toast starting `Couldn't remove the song.`; *Something* is back in the list. |

#### UT-PL-06 Delete a playlist

Who: fresh with `P` = `Doomed {run}` (3 songs) · Start: `/playlists/{P}` · Covers: F6, US-15, Q-09

| ID | Case | Steps | Expect |
|---|---|---|---|
| H1 | Delete | `More for Doomed {run}` → `Delete playlist` → `Delete playlist` | Alertdialog `Delete Doomed {run}?` · `Its 3 songs are removed from it. This can't be undone.` Then toast `Deleted Doomed {run}`, URL `/`, and the playlist isn't on Home. |
| H2 | Cancel | Open the confirmation → `Cancel` | Still on the page; nothing deleted. |
| H3 | Others will lose it | Data: `fan` has P as a favorite → open the confirmation | Text includes `1 other person has it in their favorites and will lose it.` |
| H4 | The link is dead afterwards | After H1, open `/playlists/{P}` | Not-found state. |
| H5 | Gone from a fan's favorites (P3) | Data as H3; delete; then as `fan` open `/` | `Doomed {run}` isn't in `Your favorites`. |
| R1 | Fails (`intercept`) | Open the confirmation; block `*/api/v1/playlists/{P}` → `Delete playlist` | Error toast starting `Couldn't delete Doomed {run}.`; still on the page. |

### 11.10 Edit details

#### UT-EDIT-01 Edit details

Who: fresh with `P` = `Draft {run}`, description `Old notes.` · Start: `/playlists/{P}` · Covers: F8, D-09, BR-15, US-18

| ID | Case | Steps | Expect |
|---|---|---|---|
| H1 | Rename | `Edit details` → Name `Final {run}` → `Save` | Toast `Saved`; heading `Final {run}`. |
| H2 | The dialog on open | `Edit details` | Dialog `Edit details` with Name `Draft {run}`, Description `Old notes.`; `Save` disabled; note `Public while anyone has it as a favorite, private otherwise.` |
| H3 | Change only the description | Description `New notes.` → `Save` | Page shows `New notes.`; name unchanged. |
| H4 | Clear the description | Empty the description → `Save` | No description on the page. |
| H5 | From the ⋯ menu | `More for Draft {run}` → `Edit details` | The same dialog opens. |
| H6 | Discard changes | Change the name → `Cancel` → `Discard your changes?` → `Discard` | The heading is still `Draft {run}`. |
| H7 | Keep editing | Change the name → Esc → `Keep editing` | The dialog shows the changed name. |
| E1 | Nothing changed | Open → retype the same name | `Save` disabled. |
| E2 | Blank name | Name `   ` | `Save` disabled. |
| I1 | Name max length | Type 130 characters | The field holds 120. |
| P1 | Changed meanwhile (P3) | Open the dialog; `rename(P, "Renamed {run}")`; Name `Mine {run}` → `Save` | In the dialog: `This playlist changed while you were editing. Check the details and save again.`; Name now `Renamed {run}`; `Save` disabled until a change. |
| F1 | Not for visitors | as stranger on `pl_public` | No `Edit details` (UT-PL-02-F1). |

### 11.11 Favorites

A favorite is the API's playlist follow. Every case runs on fresh users, because favoriting changes visibility.

#### UT-FAV-01 Favorite your own playlist

Who: fresh with private `P` = `Mine {run}` · Start: `/playlists/{P}` · Covers: F4, BR-12, D-06, US-19

| ID | Case | Steps | Expect |
|---|---|---|---|
| H1 | Makes it public | `Favorite` | `Favorited` (`aria-pressed="true"`); toast `Mine {run} is now public and on your profile · 1 of 5`; badge `Public playlist · on your profile`; `Copy link` enabled. |
| H2 | Others can open it now | After H1, anon opens `/playlists/{P}` | The playlist renders (UT-PL-03-H1). |
| H3 | On Home and my profile | After H1, open `/` and `/u/{me}` | `Mine {run}` under `Your favorites` / `Favorite playlists`, `by you`, count `1 of 5`. |
| H4 | Double click sends one change (P3) | Double-click `Favorite` | Ends `Favorited`; exactly one toast. |

#### UT-FAV-02 Unfavorite your own playlist

Who: fresh with `P` favorited by itself · Start: `/playlists/{P}` · Covers: BR-12, D-10

| ID | Case | Steps | Expect |
|---|---|---|---|
| H1 | Nobody else has it: private | `Favorited` | No confirmation. Toast `Mine {run} is now private` with `Undo`; badge `Private playlist · only you`. |
| H2 | Undo | H1 → `Undo` | Toast `Mine {run} is now public and on your profile · 1 of 5`; badge public again. |
| H3 | Private means not found for others | After H1, anon opens `/playlists/{P}` | Not-found state. |
| H4 | Someone else has it: stays public | Data: `fan2` (a second fresh user) has P too → `Favorited` | Toast `Mine {run} left your profile. It stays public while 1 person has it as a favorite.`; badge `Public playlist · in 1 person's favorites`. No confirmation. |

#### UT-FAV-03 Favorite someone else's playlist

Who: fresh · Start: `/playlists/{pl_public}` · Covers: BR-05, US-11

| ID | Case | Steps | Expect |
|---|---|---|---|
| H1 | Favorite | `Favorite` | `Favorited`; toast `Added Shown {run} to favorites · 1 of 5`. |
| H2 | On my Home | After H1, `/` | `Shown {run}` under `Your favorites`, meta `by Ana García · 3 songs`. |
| H3 | From someone's profile | Start `/u/t{run}.fan` → heart `Favorite Shown {run}` | Pressed; toast `Added Shown {run} to favorites · 1 of 5`. |
| N1 | Became private before the click | Data: own `P` by `fresh2`, favorited by fresh2. Open as fresh. `unfavorite(fresh2, P)` → `Favorite` | Toast `That playlist is no longer public.`; the page turns into the not-found state. |

#### UT-FAV-04 Unfavorite someone else's playlist

Who: fresh with `pl_public` as a favorite (others still have it) · Start: `/playlists/{pl_public}`

| ID | Case | Steps | Expect |
|---|---|---|---|
| H1 | Unfavorite | `Favorited` | No confirmation; toast `Removed Shown {run} from favorites` with `Undo`; `Favorite` not pressed; still on the page. |
| H2 | Undo | H1 → `Undo` | `Favorited` again; toast `Added Shown {run} to favorites · 1 of 5`. |

#### UT-FAV-05 Last favorite

Who: fresh, the **only** person with `P` = `Solo {run}` as a favorite (P is owned by `fresh2`, display name Diego Ramos, who favorited it, then unfavorited it after fresh favorited it) · Start: `/playlists/{P}` · Covers: BR-13, US-20

| ID | Case | Steps | Expect |
|---|---|---|---|
| H1 | Asks first | `Favorited` | Alertdialog `Remove Solo {run} from favorites?` · `You're the only one who has it, so it becomes private and only Diego Ramos will be able to open it.` · `Cancel`, `Remove`. |
| H2 | Remove | H1 → `Remove` | Toast `Removed Solo {run} from favorites. It's now private.` with **no** `Undo`; URL `/`. |
| H3 | Can't open it again | After H2, open `/playlists/{P}` | Not-found state. |
| H4 | Cancel | H1 → `Cancel` | Still `Favorited`; no toast. |
| H5 | From the Home shelf | Start `/` → heart `Remove Solo {run} from favorites` | The same alertdialog. |

#### UT-FAV-06 Replace a favorite

Who: fresh with `five_favorites` (own `A {run}` … `E {run}`) and a sixth own playlist `F {run}` · Start: `/playlists/{F}` · Covers: F4, BR-04, D-07, US-12

| ID | Case | Steps | Expect |
|---|---|---|---|
| H1 | The dialog | `Favorite` | Dialog `Your favorites are full` · `You can have 5. Pick one to replace with F {run}.` Radiogroup `Favorite to replace` with 5 radios A–E in that order, each `by you · becomes private`. `Replace` disabled. |
| H2 | Replace | H1 → pick `A {run}` → `Replace` | Toast `Replaced A {run} with F {run} · A {run} is now private`; `Favorited`; Home's favorites are B–F. |
| H3 | What each row says | Data: `fresh2` (Diego Ramos) also has `B {run}`. Instead of `E {run}`, fresh's fifth favorite is `Z {run}`, owned by fresh2 and kept only by fresh (as in UT-FAV-05) → H1 | `B {run}`: `by you · stays public · 1 other has it`. `Z {run}`: `by Diego Ramos · becomes private · you can't open it again`. |
| H4 | From a Discover card | Start `/discover` → any heart | The same dialog, with that card's name. |
| E1 | Cancel | H1 → `Cancel` | 5 favorites unchanged; `F {run}` not favorited; no request made. |
| E2 | Esc | H1 → Esc | Same as E1. |
| L1 | Fifth made elsewhere (P3) | Data: 4 favorites. Open the page. Favorite a 5th through the API → `Favorite` | The dialog `Your favorites are full` opens (from the API's `favorite_limit_reached`). |

### 11.12 Profile

#### UT-PROF-01 My profile

Who: owner (read-only) or fresh · Start: `/u/{username}` · Covers: BR-06, D-05, US-16

| ID | Case | Steps | Expect |
|---|---|---|---|
| H1 | My profile | as owner | Avatar with initials `AG`; heading `Ana García`; `@t{run}.owner · Mexico`. `Edit profile` with `aria-disabled` and the hint `Coming after v1`. Section `Favorite playlists`, count `1 of 5 · public, A–Z`, `Shown {run}` (`by you · 3 songs`), 4 empty slots. |
| H2 | No country | as stranger | `@t{run}.stranger` with no `·`. |
| H3 | Unfavorite from my profile | as fresh with own `P` = `Mine {run}` favorited → heart `Remove Mine {run} from favorites` | Toast `Mine {run} is now private` with `Undo`; an empty slot takes its place. |
| E1 | No favorites | as fresh | `0 of 5 · public, A–Z` and 5 `Empty favorite slot: find a playlist` links. |
| R1 | Profile fails (`intercept`) | Block `*/api/v1/users/*` → reload | `Couldn't load this profile.` with `Try again`. |

#### UT-PROF-02 Someone else's profile

Who: stranger · Start: `/u/t{run}.fan`

| ID | Case | Steps | Expect |
|---|---|---|---|
| H1 | Their favorites, A–Z | – | Heading `Ben Carter`; section `Favorite playlists` with `public, A–Z` (no count); cards `Fanned {run}`, `Shown {run}` in that order, `by Ana García`; no empty slots. |
| H2 | Favorites are public to everyone | Compare with what `fan` sees on their own profile | The same playlists in the same order. |
| H3 | Open a favorite | Click `Fanned {run}` | URL `/playlists/{pl_fanned}`. |
| H4 | Signed out | anon opens the same URL | Same content with the guest header; a heart opens `Log in to favorite playlists`. |
| F1 | No owner controls | – | No `Edit profile`, no `Log out`, no empty slots. |
| E1 | No favorites | Open `/u/t{run}.stranger` as fan | `Kenji hasn't picked any favorites yet`. |
| N1 | No such person | Open `/u/{missing}` | `There's no one called @missing-{run} here.` |

### 11.13 API roles

#### UT-ROLE-01 Collaborators and account roles

`collab` and `seed`, P3. The UI v1 has no collaborator or admin screens; these cases pin down what it shows today.

| ID | Case | Steps | Expect |
|---|---|---|---|
| H1 | Editor opens a private shared playlist | as editor, `/playlists/{pl_shared}` | The playlist renders with badge `Playlist`; rows have `Add …` (not `More for …`); no `Edit details`; `Copy link` disabled. |
| H2 | Viewer opens it too | as viewer | The same as H1. |
| H3 | Not in the editor's add menu | as editor on `/songs?q=come+together` → open the add menu | `Shared {run}` isn't listed (only playlists the person owns; Q-03 default). |
| H4 | Admin sees a normal app | as `admin` | Header has only Home, Songs, Discover, New playlist, Account menu; no admin links. |
| N1 | Admin can't open someone else's private playlist | as `admin`, `/playlists/{pl_private}` | Not-found state. |

### 11.14 Phone and tablet

#### UT-RESP-01 Phone

Viewport 390 × 844, `phone` · Who: fresh · Start: `/`

| ID | Case | Steps | Expect |
|---|---|---|---|
| H1 | Tab bar | – | `navigation` `Tabs` is displayed with `Home`, `Songs`, `Discover`, `Me`; the `Main` nav and `Account menu` aren't displayed; `New playlist` is displayed (a **+**). |
| H2 | Tabs navigate | `Songs`, `Discover`, `Me` | URLs `/songs`, `/discover`, `/u/{me}`; the current tab has `aria-current="page"`. |
| H3 | Two-line song rows | `/songs` | Each row shows the title and below it `{artist} · {album}`; the `Artist` and `Album` column headers aren't displayed. |
| H4 | Add menu as a bottom sheet | `/songs` → `Add …` | The `menu`'s bottom edge is at the bottom of the viewport (within 1 px) and it spans the width. A tap above it closes it. |
| H5 | Full-screen dialog | `New playlist` | The dialog's width and height equal the viewport's. |
| H6 | Log out on my profile | `Me` | `Log out` is displayed (UT-AUTH-02-H4). |
| H7 | No sideways scroll | Data-driven over `/`, `/songs`, `/discover`, `/u/{me}`, `/playlists/{pl_public}` | `document.documentElement.scrollWidth` ≤ `window.innerWidth`. |
| F1 | No tab bar signed out | anon, `/playlists/{pl_public}` | No `Tabs` navigation. |
| F2 | Log out only on phones | Same profile at desktop size | `Log out` on the profile isn't displayed (it's in the account menu). |

#### UT-RESP-02 Tablet

Viewport 700 × 1000, `tablet` · Who: fresh · Start: `/`

| ID | Case | Steps | Expect |
|---|---|---|---|
| H1 | Top bar, no tab bar | – | `Main` nav displayed; `Tabs` not displayed. |
| H2 | Three columns | `/discover` with at least 4 cards | The first row of cards has 3 distinct `x` positions. |
| H3 | Compact header (P3) | – | Below 800 px the nav links show no icons and `New playlist` is a **+** (its accessible name is still `New playlist`). |

### 11.15 Accessibility smoke

#### UT-A11Y-01 Accessibility smoke

P3. Run [axe-core](https://github.com/dequelabs/axe-core) (axe-selenium-python, `com.deque.html.axe-core:selenium`, or `@axe-core/testcafe`) on each screen and on each open dialog.

| ID | Case | Steps | Expect |
|---|---|---|---|
| H1 | No serious violations | Data-driven over `/login`, `/signup`, `/`, `/songs`, `/songs?q=come+together`, `/discover`, `/playlists/{pl_public}` (owner and visitor), `/u/{me}`, and the dialogs New playlist, Edit details, Replace, Log in to favorite | No `serious` or `critical` axe violations. |
| H2 | Hearts are named toggles | Any card | `button` with `aria-pressed` and a name containing the playlist name. |
| H3 | Dialogs trap and return focus | Open `New playlist` → Tab 10 times → Esc | Focus never leaves the dialog; after Esc it's back on `New playlist`. |
| H4 | Errors are linked | UT-AUTH-01-E1 | Each invalid input has `aria-invalid="true"` and `aria-describedby` pointing at its message. |
| H5 | Search count is announced | UT-SONG-02-H1 | The `N songs match …` text is in a `role="status"` element. |

## 12. Cross-cutting tests

| ID | Case | Steps | Expect |
|---|---|---|---|
| UT-X-01 | No console errors | Data-driven over every screen in UT-A11Y-01-H1, signed in | No `SEVERE` browser log entries (Chrome `goog:loggingPrefs`), except failed requests a case blocked on purpose. |
| UT-X-02 | Reload on any route (`prodimage`) | Reload `/songs?q=abc`, `/discover`, `/playlists/{pl_public}`, `/u/{me}` on port 8082 | Each renders its screen (nginx falls back to `index.html`), never an nginx 404. |
| UT-X-03 | Markup never runs (I3) | Data: playlist `<img src=x onerror=alert(1)> {run}` with description `<script>alert(2)</script>`, favorited. Visit its page, Home, the add menu and the owner's profile | The text shows literally everywhere; no alert. |
| UT-X-04 | Toast timing | Trigger any success toast | Visible, then gone after 5 s (± 1 s) without interaction; stays while the pointer is over it. |
| UT-X-05 | Cold start | First page after `make up` | Loads within 30 s; the case's waits allow for it once per run. |
| UT-X-06 | Security headers (`prodimage`, P3) | `GET http://localhost:8082/` | `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`; `GET /healthz` → `200 ok`. |

## 13. Design vs. build

[UI-Design.md](UI-Design.md) was updated on 2026-12-01 to describe the build in prod. These rows say what the tests expect where the build still differs from the design or the design leaves something open.

| ID | Topic | Difference | Test expects |
|---|---|---|---|
| D-UT-01 | Rate limit message | nginx answers `429` with HTML, so Login and Sign up show `Request failed with status 429` instead of the design's tone. | That text (UT-AUTH-01-L1) until [Q-UT-01](#14-open-questions) is answered. |
| D-UT-02 | `/playlists/abc` | A non-numeric ID gets the API's `400`, which the page shows as a load error instead of not found. | The load error (UT-PL-02-N4) until [Q-UT-02](#14-open-questions) is answered. |
| D-UT-03 | Q-09: deleting a playlist others have as a favorite | Built as the design's default: one confirmation that says how many people lose it. | UT-PL-06-H3. |
| D-UT-04 | Examples | The design's people and playlists (ana.garcia, *Road Trip*) aren't in the dev data. Since [DB-11](DB-Design.md#db-11-community-seed) (2026-12-02) the seed has five listeners named after Spider-Man characters (`peter.parker`, `mj.watson`, `miles.morales`, `ned.leeds`, `gwen.stacy`) with 13 public playlists, and 6 of `oscargm`'s are public. They have no password, so they can't be fixtures. Random content is asserted by shape, so the cases don't change; a fresh user's Discover now has 19 cards to draw from, so UT-DISC-01-H5 (13+ public playlists) no longer needs helper users. | Tests create their own users with the same display names ([§5.2](#52-users-and-playlists)). |

## 14. Open questions

| ID | Question | Test expects for now |
|---|---|---|
| Q-UT-01 | What should Login and Sign up say when nginx rate-limits them (`429`)? Proposal: "Too many attempts. Wait a minute and try again." (UI-Design.md Q-11) | `Request failed with status 429` |
| Q-UT-02 | Should `/playlists/{not a number}` show the not-found state? (UI-Design.md Q-12) | The load error |
| Q-UT-03 | Can a collaborator favorite a private playlist they can open (BR-05 says public only)? | Not tested |
| Q-UT-04 | Add `data-testid` attributes? **Answered 2026-12-02:** yes, on text without a role or name, never on controls. The TestCafe suite added them to ui-react-runlist (the list and the rule are in test-ui-testcafe `docs/SELECTORS.md`); deployed in build `aa6bc64`. | Controls by role and name; that text by `data-testid` |

---

## 15. Building the suite: Python + Selenium

**Stack:** Python 3.12+, pytest, Selenium 4, `requests` (setup through the API), pytest-xdist (parallel), axe-selenium-python (UT-A11Y).

```
ui-tests-selenium-py/
├── pytest.ini              markers (§9), default options
├── conftest.py             guard (§3), run id, API fixtures (§5), driver per test, viewport, cleanup
├── support/
│   ├── api.py              the §5.3 helpers on top of requests
│   ├── session.py          fast login (§5.4)
│   ├── network.py          block URLs with Chrome DevTools (intercept)
│   └── locate.py           by role and name, by label, the toast
├── pages/                  page objects: login, signup, header, tab_bar, home, songs, add_menu,
│                           create_dialog, discover, playlist, edit_dialog, replace_dialog, profile
└── tests/<area>/test_ut_<area>_<nn>_<flow>.py   one function per case
```

- **Driver:** a new `webdriver.Chrome` per test (function scope), so each case starts with an empty `sessionStorage`. Set the window size from the case's `phone` / `tablet` marker.
- **Fixtures:** session-scoped `owner`, `fan`, `stranger`, the fixture playlists and the catalog; function-scoped `fresh`. Each exposes `username`, `password` and an `api` session for the §5.3 helpers.
- **Locators** go in page objects. Labels → inputs with XPath, because React's generated IDs contain colons: `//input[@id=//label[normalize-space()='Password']/@for]`. Buttons by name: `//button[@aria-label='Clear search' or normalize-space()='Clear search']`.
- **Intercept:** `driver.execute_cdp_cmd("Network.enable", {})` then `driver.execute_cdp_cmd("Network.setBlockedURLs", {"urls": ["*/api/v1/tracks/random*"]})`. The block matches every method, so block a write's URL only after the page has loaded. `mock` cases need request interception with responses: run them in the Java or TestCafe suite, or with Selenium's BiDi network API where your Selenium version supports it.
- **Names:** functions are named after the case ID (`test_ut_song_02_h1_search_as_you_type`), so `-k ut_song_02` selects a flow, and the docstring starts with the ID as written here (`UT-SONG-02-H1`) for reports.

```python
# support/session.py
import requests

def fast_login(driver, ui_url, api_url, username, password, path="/"):
    """§5.4: a fresh refresh token for every case; never reuse one."""
    r = requests.post(f"{api_url}/auth/login", json={"username": username, "password": password}, timeout=10)
    r.raise_for_status()
    driver.get(f"{ui_url}/login")
    driver.execute_script(
        "sessionStorage.setItem('runlist.refresh_token', arguments[0])", r.json()["refresh_token"]
    )
    driver.get(f"{ui_url}{path}")
```

```python
# tests/auth/test_ut_auth_01_login.py
import pytest
from selenium.webdriver.support import expected_conditions as EC
from selenium.webdriver.support.ui import WebDriverWait
from pages.login import LoginPage

WRONG = "That username and password don't match. Check them and try again."


@pytest.mark.happy
@pytest.mark.p1
@pytest.mark.auth
def test_ut_auth_01_h1_log_in_with_the_username(driver, ui, fresh):
    """UT-AUTH-01-H1 log in with the username"""
    page = LoginPage(driver, ui).open()
    page.log_in(fresh.username, fresh.password)
    WebDriverWait(driver, 10).until(EC.url_to_be(f"{ui}/"))
    assert page.header.account_menu().is_displayed()


@pytest.mark.invalid
@pytest.mark.p2
@pytest.mark.auth
def test_ut_auth_01_i1_wrong_password(driver, ui, fresh, run):
    """UT-AUTH-01-I1 wrong password"""
    page = LoginPage(driver, ui).open()
    page.log_in(fresh.username, f"wrong-{run}")
    assert page.banner_text() == WRONG
    assert driver.current_url == f"{ui}/login"
```

## 16. Building the suite: Java + Selenium

**Stack:** Java 21+, JUnit 5, Selenium 4 (Chrome DevTools for `intercept`, `NetworkInterceptor` for `mock`), REST Assured or `java.net.http` for setup, AssertJ; Maven or Gradle.

```
ui-tests-selenium-java/
└── src/test/java/…/
    ├── support/
    │   ├── UiTest.java             base class: driver per test, viewport from @Tag, guard (§3)
    │   ├── TestData.java           run id, users, playlists, catalog (§5); one instance per run
    │   ├── TestDataExtension.java  creates TestData once, DELETE /me for every user at the end
    │   ├── FastLogin.java          §5.4
    │   └── Network.java            block (DevTools Network.setBlockedURLs), mock (NetworkInterceptor)
    ├── pages/                      page objects (as §15)
    ├── auth/LoginTest.java         UT-AUTH-01
    ├── songs/SearchSongsTest.java  UT-SONG-02
    └── …
```

- One test class per flow (`UT-<AREA>-<NN>`), one method per case; `@DisplayName` starts with the case ID.
- `@Tag` for the category, priority, area and the special tags; run a selection with `-Dgroups=p1` or `-DexcludedTags=prodimage,seed`.
- Parallel with `junit.jupiter.execution.parallel.enabled=true`; `serial` cases use `@ResourceLock("serial")`.
- `mock` cases: `new NetworkInterceptor(driver, Route.matching(req -> req.getUri().contains("/api/v1/playlists/random")).to(() -> req -> new HttpResponse().setStatus(200).setContent(Contents.utf8String(json))))`.

```java
@Tag("songs")
@ExtendWith(TestDataExtension.class)
class SearchSongsTest extends UiTest {

    @Test
    @Tag("happy") @Tag("p1")
    @DisplayName("UT-SONG-02-H1 search as you type")
    void searchAsYouType(TestData data) {
        FastLogin.as(driver, data.fresh(), "/songs");
        SongsPage songs = new SongsPage(driver);
        songs.search("come together");
        wait.until(ExpectedConditions.urlContains("/songs?q=come+together"));
        assertThat(songs.resultStatus()).matches("\\d+ songs? match(es)? “come together”");
        assertThat(songs.rows()).anySatisfy(row -> {
            assertThat(row.title()).isEqualTo("Come Together");
            assertThat(row.artist()).isEqualTo("The Beatles");
        });
    }

    @Test
    @Tag("failure") @Tag("intercept") @Tag("p2")
    @DisplayName("UT-SONG-02-R1 search fails")
    void searchFails(TestData data) {
        FastLogin.as(driver, data.fresh(), "/songs");
        Network.block(driver, "*/api/v1/tracks?q=*");
        new SongsPage(driver).search("come together");
        assertThat(wait.until(visibilityOfElementLocated(By.xpath("//*[@role='alert']"))).getText())
            .contains("Search isn't working right now.");
    }
}
```

## 17. Building the suite: TestCafe

**Stack:** TestCafe 3, `@testing-library/testcafe` (queries by role, label and text, the same names as §7), `@axe-core/testcafe`, Node 22+. TestCafe runs Chrome, Firefox and Safari, and mocks requests without extra tools.

```
ui-tests-testcafe/
├── .testcaferc.js          browsers, baseUrl (UI_URL), concurrency, screenshots on fail
├── support/
│   ├── api.js              the §5.3 helpers (fetch)
│   ├── fixtures.js         run id, users, playlists, catalog; cleanup in a global after hook
│   ├── login.js            fastLogin(t, user, path) (§5.4)
│   └── mocks.js            RequestMock / blocks for the R and mock cases
├── pages/                  page models
└── tests/<area>/ut-<area>-<nn>-<flow>.test.js
```

- **Don't use TestCafe `Role`.** A Role restores saved storage, which would reuse a refresh token the API has already rotated; the API then revokes the session. Use `fastLogin` in each test's `beforeEach`.
- **Tags:** `test.meta({ id: 'UT-PL-04-H1', category: 'happy', priority: 'p1', area: 'pl' })`; filter with `--test-meta priority=p1`.
- **Failure and mock cases:** `RequestMock().onRequestTo({ url: /\/api\/v1\/tracks\/random/, method: 'GET' }).respond(null, 503)` attached with `test.requestHooks(mock)`. A status `0` (network failure) can be simulated by `.respond((req, res) => res.destroy?.())` or by blocking in Chrome; a `503` exercises the same UI path for most cases.
- **Clipboard (UT-PL-04):** run Chrome with clipboard permission, or assert the fallback toast.

```js
// tests/playlist/ut-pl-03-signed-out.test.js
import { screen } from '@testing-library/testcafe';
import { fixtures } from '../../support/fixtures';

fixture('UT-PL-03 Playlist page signed out').page`${process.env.UI_URL}/login`;

test.meta({ id: 'UT-PL-03-U1', category: 'unauth', priority: 'p2', area: 'pl' })(
  'UT-PL-03-U1 favorite asks to log in',
  async (t) => {
    await t.navigateTo(`/playlists/${fixtures.plPublic.id}`);
    await t.click(screen.getByRole('button', { name: 'Favorite' }));
    const dialog = screen.getByRole('dialog', { name: 'Log in to favorite playlists' });
    await t.expect(dialog.exists).ok();
    await t.expect(screen.getByText('Favorites appear on your profile. You can keep up to 5.').exists).ok();
  },
);
```

```js
// tests/home/ut-home-04-discover-shelf.test.js: an empty state through a mock
import { RequestMock } from 'testcafe';
import { screen } from '@testing-library/testcafe';
import { fastLogin } from '../../support/login';

const noPlaylists = RequestMock()
  .onRequestTo(/\/api\/v1\/playlists\/random/)
  .respond({ items: [], limit: 4, offset: 0, total: 0 }, 200, { 'content-type': 'application/json' });

fixture('UT-HOME-04 Playlists to discover').page`${process.env.UI_URL}/login`;

test.requestHooks(noPlaylists).meta({ id: 'UT-HOME-04-E1', category: 'empty', priority: 'p3', mock: 'yes' })(
  'UT-HOME-04-E1 nothing left to discover',
  async (t) => {
    await fastLogin(t, await t.fixtureCtx.fresh(), '/');
    await t.expect(screen.getByText("You've favorited everything we found").exists).ok();
  },
);
```
