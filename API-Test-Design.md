# API Test Design

The test cases for every endpoint of the REST API, written so they can be built as an automated suite in **Python with Tavern** (pytest) or in **Java with JUnit 5** (REST Assured). Every endpoint has a happy path and the basic negative cases: **unauthenticated**, **invalid** input and **empty** input, plus not found, forbidden, stale version and limits where the contract defines them.

The expected results come from [API-Design.md](API-Design.md) (the contract) and [REQUIREMENTS.md](REQUIREMENTS.md) (requirement IDs, and what the implementation adds). Where the two disagree, [Design vs. implementation](#11-design-vs-implementation) says which one the test follows.

**Contents**

1. [Scope](#1-scope)
2. [Environment](#2-environment)
3. [Principles](#3-principles)
4. [Test data and fixtures](#4-test-data-and-fixtures)
5. [Standard negative cases](#5-standard-negative-cases)
6. [Common assertions](#6-common-assertions)
7. [IDs, tags and priorities](#7-ids-tags-and-priorities)
8. [Endpoint inventory](#8-endpoint-inventory)
9. [Test cases by endpoint](#9-test-cases-by-endpoint)
10. [Cross-cutting tests](#10-cross-cutting-tests)
11. [Design vs. implementation](#11-design-vs-implementation)
12. [Open questions](#12-open-questions)
13. [Building the suite: Tavern](#13-building-the-suite-tavern)
14. [Building the suite: JUnit 5](#14-building-the-suite-junit-5)

---

## 1. Scope

**In scope**

- Every endpoint in the [endpoint index](API-Design.md#endpoint-index) of API-Design.md, including the ones marked **(UI)**.
- Including `PUT /me/password`, `GET /playlists/shared/{share_token}/tracks`, the `/admin` catalog writes (role `curator` and above) and `PUT /admin/users/{username}/role` and `…/password` (role `admin`).
- Cross-cutting behavior: the error envelope, paging limits, API versions, unknown routes, methods and media types, bad tokens.

**Out of scope**

- Load and performance tests, and security testing beyond authentication and authorization.
- Database-only rules with no API path (they belong to db-postgresql-runlist's own checks).
- The web UI: its end-to-end tests are designed in [UI-Test-Design.md](UI-Test-Design.md).
- **prod.** See [Environment](#2-environment).

## 2. Environment

| Setting | Value |
|---|---|
| Target | **dev only**: the local Docker stack. Database `make up` in db-postgresql-runlist, API `make up` in restapi-spring-runlist. |
| Base URL | `http://localhost:8081/api/v1`, read from `BASE_URL`. |
| Admin account | `APP_ADMIN_USERNAME` / `APP_ADMIN_PASSWORD`, the same values as the API's `.env` (the seed's super user, `oscargm`, role `admin`). Read from the environment, never committed. Only the `admin` tests need it. |
| Clean state | `make reset` in the database repo reloads the seed, then restart the API so it sets the super user's password again (OPS-13). The suite must not *need* a reset: it creates its own data (see [Principles](#3-principles)). |

**Never run the suite against prod.** prod (GCP project `runlist-514701`) is on the free tier and holds real data. The suite's setup must **refuse to start** unless the host of `BASE_URL` is `localhost` or `127.0.0.1`.

## 3. Principles

1. **Each test creates what it changes.** Tests sign up their own users and create their own playlists, with names that include a run ID (`{run}`). They never change the seed's data (oscargm's playlists, library and follows).
2. **Read-only fixtures are shared; writable ones are not.** Users and playlists that tests only read are created once per run. A test that adds, moves or removes tracks, deletes a playlist or changes favorites works on a playlist or user of its own.
3. **No absolute counts on shared data.** Don't assert "the catalog has 792 artists" or "the owner has 3 playlists". Assert relations instead: the item is in the list, `total` equals the number of items read, `track_count` equals the length of the track list, the list is in the documented order.
4. **Resolve IDs by stable keys.** Catalog IDs change when the seed changes. The fixtures look them up by slug at the start of the run (`the-beatles`, `abbey-road`) and tests use the resolved values.
5. **Assert status, then error code, then shape.** Check `error.code` and, for validation errors, `error.details[].field`. Don't assert `error.message` text: it's for people and may change.
6. **Versions are opaque.** Read the `ETag` and send it back. Compare versions; never compute the next one (PL-26).
7. **Clean up.** At the end of the run, `DELETE /me` for every user the run created. It cascades to their playlists, collaborations, library and follows. Catalog rows created by the `admin` tests can't be deleted through the API; they stay until the next `make reset` (see [`admin` tag](#7-ids-tags-and-priorities)).
8. **Tokens expire after 15 minutes.** A run that takes longer refreshes the fixture users' tokens (or logs in again) before they expire.
9. **Parallel runs.** Cases that compare a shared counter before and after (an artist's `follower_count`) are tagged `serial`. Everything else can run in parallel.

## 4. Test data and fixtures

### 4.1 Placeholders

The test tables use these placeholders. Tavern uses the same `{name}` syntax; in JUnit they are fields of the fixture objects.

| Placeholder | Value |
|---|---|
| `{run}` | 6 random lowercase hex characters, new for each run, e.g. `a3f09c`. |
| `as X` | The request sends `Authorization: Bearer {X.token}`. |
| `anon` | The request sends no `Authorization` header. |
| `{missing_id}` | `999999999`: a numeric ID that doesn't exist. |
| `{missing}` | `missing-{run}`: a slug or username that doesn't exist. |
| `{bad_token}` | `not-a-jwt` |
| `{tampered_token}` | A valid access token with its last 4 characters changed (a bad signature). |
| `{etag}` | The playlist's current `ETag`, from a `GET` just before the write. |
| `{stale}` | `"999999"`: an `If-Match` that doesn't match the current version. |

### 4.2 Users (created once per run)

Usernames match `^[a-z0-9_.]{3,30}$`. All fixture users have the password `{pw}` = `Test-pass-{run}` and the email `<username>@example.com`.

| Fixture | Username | Role in the data |
|---|---|---|
| `owner` | `t{run}.owner` | Owns the three fixture playlists. |
| `editor` | `t{run}.editor` | Editor on `pl_shared`. |
| `viewer` | `t{run}.viewer` | Viewer on `pl_shared`. |
| `stranger` | `t{run}.stranger` | No relation to any fixture playlist. Follows `owner` (as does `editor`, who followed first). |
| `admin` | `APP_ADMIN_USERNAME` | The seed's super user, `oscargm` (user 1, role `admin`). Only for `admin` tests. |
| `fresh` | `t{run}.f<n>` | **Function-scoped:** a new user for one test, signed up and logged in by the test. Used when a test needs exact counts, an empty list or a limit. |

Each fixture user exposes `username`, `user_id`, `token` (access token) and `refresh` (refresh token).

### 4.3 Playlists (created once per run, read-only)

| Fixture | Name | Owner | State |
|---|---|---|---|
| `pl_private` | `Hidden {run}` | owner | Private: no favorites. Tracks `{t1}`, `{t2}`, `{t3}`. |
| `pl_public` | `Shown {run}` | owner | Public: the owner has it as a favorite. Tracks `{t1}`, `{t2}`, `{t3}`. |
| `pl_shared` | `Shared {run}` | owner | Private, with `editor` (editor) and `viewer` (viewer). Tracks `{t1}`, `{t2}`, `{t3}`. |
| `pl_fresh` | `Fresh {run} <n>` | the test's actor | **Function-scoped:** created by the test, with `{t1}`, `{t2}`, `{t3}`, for tests that write to the track list or delete. |

### 4.4 Catalog (resolved once per run)

The Beatles, Pink Floyd, José José and Daft Punk are written by hand in the seed, so their facts are stable. Everything else is looked up.

| Placeholder | How it's resolved | Value or check |
|---|---|---|
| `{band}` | constant | `the-beatles` (group, GB, formed 1960, disbanded 1970) |
| `{band2}` | constant | `pink-floyd` (Richard Wright has two stints: 1965–1979 and 1987–2008) |
| `{solo}` | constant | `jose-jose` (a solo artist linked to a person) |
| `{album_slug}` | constant | `abbey-road` |
| `{album_id}` | `GET /artists/the-beatles/albums/abbey-road` → `album_id` | Abbey Road, released `1969-09-26`, `studio`. |
| `{label_slug}` | the same response → `label.slug` | Apple |
| `{t1}` … `{t5}` | `GET /albums/{album_id}/tracks` → the first 5 `track_id` | `{t1}` *Come Together*, `{t2}` *Something* |
| `{song_id}` | the same response → `song_id` of `{t2}` | *Something*, written by George Harrison |
| `{person_id}` | `GET /artists/the-beatles/members` → `person_id` of George Harrison | |
| `{genre_id}` | `GET /genres` → `genre_id` of `Rock` | |
| `{t_many}` | `GET /tracks/random?limit=25` → 21 distinct `track_id` | For the 20-track limit. |

### 4.5 Run setup and teardown

```mermaid
sequenceDiagram
    participant S as Suite setup
    participant A as API (dev)
    S->>S: refuse unless BASE_URL host is localhost
    S->>A: GET /reference/playlist-roles (API is up)
    S->>A: POST /users × 4, POST /auth/login × 4
    S->>A: catalog lookups (4.4)
    S->>A: as owner: POST /playlists × 3
    S->>A: as owner: PUT /me/following/playlists/{pl_public}
    S->>A: as owner: PUT /playlists/{pl_shared}/collaborators/{editor|viewer}
    S->>A: as editor, then as stranger: PUT /me/following/users/{owner}
    Note over S,A: tests run
    S->>A: DELETE /me for every user the run created
```

## 5. Standard negative cases

The test tables refer to these by code. Each endpoint lists the ones that apply to it, with its own request.

| Code | Category | How to produce it | Expected |
|---|---|---|---|
| **U1** | unauth | No `Authorization` header on an endpoint that needs a token. | `401 unauthorized`, header `WWW-Authenticate: Bearer` |
| **U2** | unauth | `Authorization: Bearer {bad_token}` | `401 invalid_token`, `WWW-Authenticate` contains `error="invalid_token"` |
| **U3** | unauth | `Authorization: Bearer {tampered_token}` | `401 invalid_token` |
| **U4** | unauth | The token of an account that was deleted. | `401` (AUTH-13) |
| **U5** | unauth | An expired access token (needs a short TTL, see [X-09](#10-cross-cutting-tests)). | `401 invalid_token` |
| **I1** | invalid | Malformed JSON body: `{"name": ` | `400 bad_request` |
| **I2** | invalid | A path or query value of the wrong type: `/playlists/abc`, `?limit=abc` | `400 bad_request` |
| **I3** | invalid | A body field that fails validation: format, length, range. | `422 validation_failed`, `details[].field` names the field |
| **I4** | invalid | Paging out of range: `limit=0`, `limit=101`, `offset=-1` | `422 validation_failed` |
| **I5** | invalid | A body value that refers to something that doesn't exist. | `422` with the specific code (`unknown_track`, `unknown_country`…) |
| **E1** | empty | No body on an endpoint that needs one. | `400 bad_request` |
| **E2** | empty | Body `{}`. | `422 validation_failed`, one `details` entry per required field |
| **E3** | empty | Required strings sent as `""` or `"   "`. | `422 validation_failed` |
| **E4** | empty | A required list sent as `[]`. | `422 validation_failed` |
| **E5** | empty | A required query parameter sent empty (`?q=`) or left out. | `422` when empty; `400 bad_request` when left out |
| **N1** | not found | An ID, slug or username that doesn't exist. | `404 not_found` |
| **N2** | not found | A playlist the caller can't view (private, caller is anon or a stranger). | `404`, **not** `403` (ROLE-13) |
| **F1** | forbidden | The caller can view the playlist but lacks the role (viewer writing, editor changing details, listener on `/admin`). | `403 forbidden` |
| **P1** | precondition | `If-Match: {stale}` | `412 precondition_failed` |
| **P2** | precondition | No `If-Match` on a track-list write. | `428 precondition_required` |
| **P3** | precondition | Weak tag `If-Match: W/"<version>"` | `412` (PL-25) |
| **C1** | conflict | A unique value that is already taken. | `409` with the specific code |

**Public endpoints.** On an endpoint that needs no token, "unauth" means two checks: **anon** gets the normal answer (`200`), and a bad token (**U2**) is refused with `401`, because a token that is sent is always checked. U2 for every public endpoint is the data-driven test [X-02](#10-cross-cutting-tests); the per-endpoint tables list only the anon check.

**Protected endpoints.** Each table lists **U1**. U2 and U3 for every protected endpoint are the data-driven test [X-01](#10-cross-cutting-tests).

**"n/a"** in a table means the category can't apply (for example, "empty" on an endpoint that takes no input).

## 6. Common assertions

Apply these on every response of the matching kind.

| Response | Assert |
|---|---|
| Any | `Content-Type: application/json` (except `204`). |
| Error | Body matches the [error envelope](#error-envelope). `error.code` is the expected code. |
| Paged list | `items` is an array, `limit` and `offset` echo the request (defaults 20 and 0), `total` ≥ `len(items)`, `len(items)` ≤ `limit`. |
| Playlist read or write | `ETag` matches `^"\d+"$`. After a track-list write the new `ETag` differs from the one sent. |
| `201` | `Location` header where the endpoint defines one, matching the new resource's URL. |
| Timestamps | Match `^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}:\d{2}(\.\d+)?Z$` (GEN-05). |
| Durations | `duration` matches `^(\d+:)?\d{1,2}:\d{2}$` (GEN-07). |
| Never | No `password`, `password_hash` or `auth_subject` in any body. `email` only in the caller's own `GET /me`. `share_token` only for the owner. |

<a id="error-envelope"></a>**Error envelope** (JSON Schema, for Tavern's `verify_response_with` or a REST Assured schema matcher):

```json
{
  "type": "object",
  "required": ["error"],
  "properties": {
    "error": {
      "type": "object",
      "required": ["code", "message"],
      "properties": {
        "code": { "type": "string", "pattern": "^[a-z_]+$" },
        "message": { "type": "string", "minLength": 1 },
        "details": {
          "type": "array",
          "items": { "type": "object", "required": ["field", "message"] }
        }
      }
    }
  }
}
```

## 7. IDs, tags and priorities

**IDs.** Each endpoint has an ID `T-<AREA>-<NN>`, and each case appends its category letter and a number: `T-PL-01-H1` is the first happy path of `POST /playlists`, `T-PL-01-I2` its second invalid case. The letter is the [category](#5-standard-negative-cases): **H** happy, **U** unauth, **I** invalid, **E** empty, **N** not found, **F** forbidden, **P** precondition, **C** conflict, **L** limit. **U**, **N**, **F** and **P** cases are numbered with their [standard code](#5-standard-negative-cases), so `U1` is always "no token" and `N2` always "can't view"; a second case with the same code adds a letter (`N1b`). The other letters number the endpoint's cases in order. Table rows without a number (`U`, `I / E`) are notes, not tests. IDs are stable: add new ones, never renumber. Put the ID at the start of the test name so reports can be traced back here.

**Tags** (pytest markers in Tavern, `@Tag` in JUnit):

| Tag | Meaning |
|---|---|
| `happy`, `unauth`, `invalid`, `empty`, `notfound`, `forbidden`, `precondition`, `conflict`, `limit` | The case's category, from its letter. |
| `p1`, `p2`, `p3` | Priority (below). |
| the area in lower case: `auth`, `account`, `users`, `playlists`, `tracks`, `collaborators`, `library`, `follows`, `catalog`, `search`, `reference`, `admin`, `cross` | For running one area. |
| `admin` | Needs the admin credentials, and leaves catalog rows in the dev database. Opt-in: run with `-m admin` / `-Dgroups=admin`. |
| `serial` | Compares a shared counter; don't run in parallel. |

**Priorities**

| Priority | Which cases | When to run |
|---|---|---|
| **p1** (smoke) | Every `H1`. | Every build. |
| **p2** | Every other case unless marked (P3). | Every build. |
| **p3** | Limit cases (`L`), cases marked **(P3)**: slow, many requests, or need special setup. | Nightly, or before a release. |

## 8. Endpoint inventory

Auth: **–** public · **✓** any logged-in user · **– / ✓** public for public playlists · **owner**, **editor**, **collab** (owner or collaborator) · **curator**, **admin** (account role).

| ID | Method | Path | Auth |
|---|---|---|---|
| T-AUTH-01 | `POST` | `/auth/login` | – |
| T-AUTH-02 | `POST` | `/auth/refresh` | – |
| T-AUTH-03 | `POST` | `/auth/logout` | – |
| T-ACC-01 | `POST` | `/users` | – |
| T-ACC-02 | `GET` | `/me` | ✓ |
| T-ACC-03 | `PATCH` | `/me` | ✓ |
| T-ACC-04 | `DELETE` | `/me` | ✓ |
| T-ACC-05 | `PUT` | `/me/password` | ✓ |
| T-ACC-06 | `GET` | `/me/playlists` | ✓ |
| T-ACC-07 | `GET` | `/me/feed` | ✓ |
| T-USR-01 | `GET` | `/users/{username}` | – |
| T-USR-02 | `GET` | `/users/{username}/playlists` | – |
| T-USR-03 | `GET` | `/users/{username}/favorites` | – |
| T-USR-04 | `GET` | `/users/{username}/followers` | – |
| T-USR-05 | `GET` | `/users/{username}/following` | – |
| T-PL-01 | `POST` | `/playlists` | ✓ |
| T-PL-02 | `GET` | `/playlists/{id}` | – / ✓ |
| T-PL-03 | `PATCH` | `/playlists/{id}` | owner |
| T-PL-04 | `DELETE` | `/playlists/{id}` | owner |
| T-PL-05 | `GET` | `/playlists/random` | – / ✓ |
| T-PL-06 | `GET` | `/playlists/shared/{share_token}` | – |
| T-PL-07 | `POST` | `/playlists/{id}/share-token` | owner |
| T-PL-08 | `POST` | `/playlists/{id}/copy` | ✓ |
| T-PLT-01 | `GET` | `/playlists/{id}/tracks` | – / ✓ |
| T-PLT-02 | `GET` | `/playlists/shared/{share_token}/tracks` | – |
| T-PLT-03 | `POST` | `/playlists/{id}/tracks` | editor |
| T-PLT-04 | `POST` | `/playlists/{id}/tracks/move` | editor |
| T-PLT-05 | `DELETE` | `/playlists/{id}/tracks/{position}` | editor |
| T-PLT-06 | `DELETE` | `/playlists/{id}/tracks?track_id=` | editor |
| T-COL-01 | `GET` | `/playlists/{id}/collaborators` | collab |
| T-COL-02 | `PUT` | `/playlists/{id}/collaborators/{username}` | owner |
| T-COL-03 | `DELETE` | `/playlists/{id}/collaborators/{username}` | owner, self |
| T-LIB-01 | `GET` | `/me/tracks` | ✓ |
| T-LIB-02 | `PUT` | `/me/tracks/{track_id}` | ✓ |
| T-LIB-03 | `DELETE` | `/me/tracks/{track_id}` | ✓ |
| T-LIB-04 | `GET` | `/me/tracks/contains?ids=` | ✓ |
| T-LIB-05 | `GET` | `/me/albums` | ✓ |
| T-LIB-06 | `PUT` | `/me/albums/{album_id}` | ✓ |
| T-LIB-07 | `DELETE` | `/me/albums/{album_id}` | ✓ |
| T-FOL-01 | `PUT` | `/me/following/playlists/{id}` | ✓ |
| T-FOL-02 | `DELETE` | `/me/following/playlists/{id}` | ✓ |
| T-FOL-03 | `PUT` | `/me/following/artists/{slug}` | ✓ |
| T-FOL-04 | `DELETE` | `/me/following/artists/{slug}` | ✓ |
| T-FOL-05 | `PUT` | `/me/following/users/{username}` | ✓ |
| T-FOL-06 | `DELETE` | `/me/following/users/{username}` | ✓ |
| T-FOL-07 | `GET` | `/me/following/artists` | ✓ |
| T-FOL-08 | `GET` | `/me/following/playlists` | ✓ |
| T-FOL-09 | `GET` | `/playlists/{id}/followers` | – / ✓ |
| T-CAT-01 | `GET` | `/artists` | – |
| T-CAT-02 | `GET` | `/artists/{slug}` | – |
| T-CAT-03 | `GET` | `/artists/{slug}/albums` | – |
| T-CAT-04 | `GET` | `/artists/{slug}/members` | – |
| T-CAT-05 | `GET` | `/artists/{slug}/albums/{album_slug}` | – |
| T-CAT-06 | `GET` | `/albums/{id}` | – |
| T-CAT-07 | `GET` | `/albums/{id}/tracks` | – |
| T-CAT-08 | `GET` | `/tracks?q=` | – |
| T-CAT-09 | `GET` | `/tracks/random` | – |
| T-CAT-10 | `GET` | `/tracks/{id}` | – |
| T-CAT-11 | `GET` | `/songs/{id}` | – |
| T-CAT-12 | `GET` | `/songs/{id}/recordings` | – |
| T-CAT-13 | `GET` | `/people/{id}` | – |
| T-CAT-14 | `GET` | `/genres` | – |
| T-CAT-15 | `GET` | `/genres/{id}/albums` | – |
| T-CAT-16 | `GET` | `/labels/{slug}` | – |
| T-SRC-01 | `GET` | `/search?q=` | – |
| T-REF-01 | `GET` | `/reference/{name}` | – |
| T-ADM-01 | `POST` | `/admin/artists` | curator |
| T-ADM-02 | `PATCH` | `/admin/artists/{id}` | curator |
| T-ADM-03 | `POST` | `/admin/albums` | curator |
| T-ADM-04 | `POST` | `/admin/albums/{id}/tracks` | curator |
| T-ADM-05 | `PUT` | `/admin/albums/{id}/genres` | curator |
| T-ADM-06 | `POST` | `/admin/songs/{id}/credits` | curator |
| T-ADMU-01 | `PUT` | `/admin/users/{username}/role` | admin |
| T-ADMU-02 | `PUT` | `/admin/users/{username}/password` | admin |

74 endpoints.

---

## 9. Test cases by endpoint

Each endpoint starts with its auth, the requirements it covers, and the data it uses. In the tables, **Request** shows only what differs from the happy path.

### 9.1 Authentication

#### T-AUTH-01 `POST /auth/login`

Auth: – · Covers: AUTH-06, AUTH-09, AUTH-10, AUTH-11, AUTH-17 · Data: `fresh`

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Log in with the username | `{ "username": "{fresh}", "password": "{pw}" }` | `200`. `access_token` is a JWT (three dot-separated Base64URL parts), `token_type` `Bearer`, `expires_in` `900`, `refresh_token` non-empty, `refresh_expires_in` `1209600`. Headers `Cache-Control: no-store`, `Pragma: no-cache`. |
| H2 | Log in with the email | `username`: `{fresh}@example.com` | `200`, same shape. |
| H3 | The access token works | `GET /me` with the token from H1 | `200`, `username` is `{fresh}`. |
| H4 | JWT claims (P3) | Decode the token from H1 (no signature check) | `alg` `HS256`; `sub`, `iss`, `aud`, `iat`, `nbf`, `exp`, `jti` present; `exp − iat` = 900; `preferred_username` = `{fresh}`. |
| I1 | Wrong password | `password`: `wrong-{run}` | `401 invalid_credentials` |
| I2 | Unknown user | `username`: `{missing}` | `401 invalid_credentials`, the same body as I1. |
| I3 | Malformed JSON | `{"username": ` | `400 bad_request` |
| E1 | Empty object | `{}` | `422 validation_failed`, details for `username` and `password` |
| E2 | Blank strings | `{ "username": "", "password": "  " }` | `422 validation_failed` |
| E3 | No body | – | `400 bad_request` |
| U | – | n/a: public. U2 in X-02. | |

#### T-AUTH-02 `POST /auth/refresh`

Auth: – · Covers: AUTH-07, AUTH-15, AUTH-16 · Data: `fresh`, logged in

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Exchange a refresh token | `{ "refresh_token": "{fresh.refresh}" }` | `200`, the same shape as login. The new `refresh_token` differs from the old one. `Cache-Control: no-store`. |
| H2 | The new access token works | `GET /me` with it | `200` |
| I1 | Reuse of a used token revokes the family | After H1, send the **old** refresh token again; then send the **new** one from H1 | Both `401 invalid_grant` (AUTH-15). |
| I2 | Unknown token | `refresh_token`: `abc` | `401 invalid_grant` |
| I3 | An access token instead of a refresh token | `refresh_token`: `{fresh.token}` | `401 invalid_grant` |
| I4 | Token after logout | Logout, then refresh with the same token | `401 invalid_grant` |
| I5 | Malformed JSON | | `400 bad_request` |
| E1 | Empty object | `{}` | `422 validation_failed`, field `refresh_token` |
| E2 | Blank token | `refresh_token`: `""` | `422 validation_failed` |
| E3 | No body | | `400 bad_request` |
| U | – | n/a: public | |

#### T-AUTH-03 `POST /auth/logout`

Auth: – · Covers: AUTH-08 · Data: `fresh`, logged in

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | End a session | `{ "refresh_token": "{fresh.refresh}" }` | `204`. A later refresh with that token gets `401 invalid_grant`. |
| H2 | Unknown token is ignored | `refresh_token`: `abc` | `204` |
| H3 | The access token still works until it expires (P3) | After H1, `GET /me` with `{fresh.token}` | `200`: access tokens are stateless and can't be revoked. |
| I1 | Malformed JSON | | `400 bad_request` |
| E1 | Empty object | `{}` | `422 validation_failed`, field `refresh_token` |
| E2 | No body | | `400 bad_request` |
| U | – | n/a: public | |

### 9.2 Account

#### T-ACC-01 `POST /users` (sign up)

Auth: – · Covers: ACC-03 to ACC-08, AUTH-20 · Data: new usernames `t{run}.s<n>`

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Sign up with every field | `{ "username": "t{run}.s1", "display_name": "Sofía López", "email": "t{run}.s1@example.com", "password": "{pw}", "country_code": "ES" }` | `201`, `Location: /api/v1/users/t{run}.s1`. Body: `user_id`, `username`, `display_name` `Sofía López`, `country_code` `ES`, `bio` null, `avatar_url` null, `is_verified` false, `follower_count` 0, `following_count` 0, `created_at`. No `password`. |
| H2 | Without a country | leave out `country_code` | `201`, `country_code` null |
| H3 | Lower-case country is stored upper case | `country_code`: `es` | `201`, `country_code` `ES` |
| H4 | The new account can log in | `POST /auth/login` with H1's username and password | `200` |
| I1 | Username with invalid characters | `username`: `Bad Name!` | `422`, field `username` |
| I2 | Username too short / too long | `ab`; 31 characters | `422`, field `username` |
| I3 | Invalid email | `email`: `not-an-email` | `422`, field `email` |
| I4 | Unknown country | `country_code`: `ZZ` | `422 unknown_country` |
| I5 | Password too short | 7 characters | `422`, field `password` (design code `weak_password`; see [D-T-01](#11-design-vs-implementation)) |
| I6 | Password over 72 bytes but not 72 characters | 37 × `é` (74 bytes) | `422 password_too_long` |
| I7 | `display_name` over 80 characters | 81 characters | `422`, field `display_name` |
| I8 | Malformed JSON | | `400 bad_request` |
| C1 | Username taken | H1's username, a new email | `409 username_taken` |
| C2 | Email taken | a new username, H1's email | `409 email_taken` |
| E1 | Empty object | `{}` | `422 validation_failed`, details for `username`, `display_name`, `email`, `password` |
| E2 | Blank strings | every required field `""` | `422 validation_failed` |
| E3 | No body | | `400 bad_request` |
| U | – | n/a: public, no token needed (ACC-03) | |

#### T-ACC-02 `GET /me`

Auth: ✓ · Covers: ACC-09, ROLE-08, G-04 · Data: `owner`, `fresh`

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Own profile | as owner | `200`. `username` `{owner}`, `email` `{owner}@example.com`, `owned_playlist_count` and `favorite_count` are integers, `role` `listener`. |
| H2 | Counts of a new user | as fresh | `owned_playlist_count` 0, `favorite_count` 0 |
| H3 | Counts follow changes (P3) | as fresh: create 2 playlists, favorite 1 | `owned_playlist_count` 2, `favorite_count` 1 |
| U1 | No token | anon | `401 unauthorized` |
| U4 | Deleted account | see T-ACC-04 H1 | `401` |
| I / E | – | n/a: no input | |

#### T-ACC-03 `PATCH /me`

Auth: ✓ · Covers: ACC-10 to ACC-14, GEN-13 · Data: `fresh`

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Change the bio | `{ "bio": "Road trips and boleros." }` | `200`, `bio` updated, `display_name` unchanged. `GET /me` shows the new bio. |
| H2 | Change several fields | `display_name`, `avatar_url` `https://example.com/a.png`, `country_code` `mx` | `200`, values updated, `country_code` `MX` |
| H3 | `null` clears a nullable field | `{ "bio": null }` | `200`, `bio` null |
| I1 | Username can't change | `{ "username": "t{run}.new" }` | `422 username_immutable` |
| I2 | `avatar_url` not http(s) | `ftp://example.com/a.png` | `422`, field `avatar_url` |
| I3 | Too long | `display_name` 81 characters; `bio` 2001 characters | `422`, the field named |
| I4 | Unknown country | `country_code`: `ZZ` | `422 unknown_country` |
| I5 | Malformed JSON | | `400 bad_request` |
| E1 | Blank or null display name | `display_name`: `"  "`; `display_name`: `null` | `422`, field `display_name` (ACC-13) |
| E2 | Empty object | `{}` | `200`, profile unchanged ([Q-T-01](#12-open-questions)) |
| E3 | No body | | `400 bad_request` |
| U1 | No token | anon | `401 unauthorized` |

#### T-ACC-04 `DELETE /me`

Auth: ✓ · Covers: ACC-15 to ACC-17, AUTH-13 · Data: `fresh` with a playlist, a liked track and a follow of `owner`

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Delete the account | as fresh | `204`. Then: `GET /users/{fresh}` → `404`; `GET /me` with the old token → `401`; refresh with the old refresh token → `401 invalid_grant`; login → `401 invalid_credentials`; the fresh user's playlist → `404`. |
| H2 | Follower counts are corrected | Before: fresh follows owner | `GET /users/{owner}` `follower_count` is one less than before (`serial`). |
| H3 | Entries added to someone else's playlist stay (P3) | fresh is an editor on the owner's `pl_fresh` and adds `{t4}`; delete fresh | The entry stays; its `added_by` is null (ACC-16). |
| U1 | No token | anon | `401 unauthorized` |
| I / E | – | n/a: no input | |

#### T-ACC-05 `PUT /me/password`

Auth: ✓ · Covers: AUTH-20, AUTH-21 · Data: `fresh`, logged in twice (two sessions)

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Change the password | `{ "current_password": "{pw}", "new_password": "New-pass-{run}" }` | `204`. Login with the new password → `200`; with the old one → `401 invalid_credentials`. |
| H2 | Other sessions are signed out | After H1, refresh with the other session's refresh token | `401 invalid_grant` |
| I1 | Wrong current password | `current_password`: `wrong-{run}` | `422 wrong_password` |
| I2 | New password too short | `new_password`: 7 characters | `422`, field `new_password` |
| I3 | Malformed JSON | | `400 bad_request` |
| E1 | Empty object | `{}` | `422 validation_failed`, both fields |
| E2 | No body | | `400 bad_request` |
| U1 | No token | anon | `401 unauthorized` |

#### T-ACC-06 `GET /me/playlists`

Auth: ✓ · Covers: ACC-18, G-07 to G-09 · Data: `owner`, `editor`, the fixture playlists, `fresh`

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Owned and shared playlists | as owner | `200`, paged. Contains `pl_private`, `pl_public`, `pl_shared`, each with `my_role` `owner`, `visibility`, `track_count` 3, `version`. |
| H2 | A collaborator sees the shared one | as editor | Contains `pl_shared` with `my_role` `editor`. |
| H3 | Filter by role | as editor, `?role=owner` | `pl_shared` is not in the list; every item has `my_role` `owner`. |
| H4 | Sort by name, accent- and case-insensitive | as fresh, after creating `Ébano`, `alpha`, `Beta`; `?sort=name` | Order: `alpha`, `Beta`, `Ébano`. |
| H5 | Sort by last added | as fresh, two playlists; add a track to the older one; `?sort=last_added` | The older playlist comes first; it has `last_added_at`, the other has `last_added_at` null and comes last. |
| H6 | Contains a track | as owner, `?contains_track={t1}` | `contains_track` true on the fixture playlists; false on a playlist the owner created without tracks. |
| H7 | `is_favorite` | as owner | `pl_public` true, `pl_private` false. |
| I1 | Unknown role | `?role=admin` | `422 invalid_role` |
| I2 | Unknown sort | `?sort=random` | `422 invalid_sort` |
| I3 | Wrong type | `?contains_track=abc` | `400 bad_request` |
| I4 | Not positive | `?contains_track=0` | `422` |
| I5 | Paging out of range | `?limit=0`, `?limit=101`, `?offset=-1` | `422` |
| E1 | No playlists | as fresh | `200`, `items` `[]`, `total` 0 |
| U1 | No token | anon | `401 unauthorized` |

#### T-ACC-07 `GET /me/feed`

Auth: ✓ · Covers: ACC-19 · Data: `viewer`, `pl_fresh` owned by owner with viewer as viewer and editor as editor

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Entries of a playlist the caller collaborates on | editor adds `{t4}` to the playlist; then as viewer | `200`. The newest item is `{t4}` in that playlist; items are ordered by `added_at` descending. |
| H2 | Entries of a followed playlist | as fresh, favorite `pl_public` | The feed contains `pl_public`'s entries. |
| I1 | Paging out of range | `?limit=101` | `422` |
| E1 | Empty feed | as fresh | `200`, `items` `[]` |
| U1 | No token | anon | `401 unauthorized` |

### 9.3 Users

#### T-USR-01 `GET /users/{username}`

Auth: – · Covers: USR-01, USR-02, USR-05 · Data: `owner`, `stranger`

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Public profile | anon, `/users/{owner}` | `200`: `user_id`, `username`, `display_name`, `bio`, `country_code`, `avatar_url`, `is_verified`, `follower_count`, `following_count`. No `email`, no `is_followed_by_me`. |
| H2 | `is_followed_by_me` with a token | as stranger (follows owner) | `is_followed_by_me` true. As viewer (doesn't follow owner): false. |
| N1 | Unknown user | `/users/{missing}` | `404 not_found` |
| I1 | Username that can't exist | `/users/BAD%20NAME` | `404 not_found` |
| E | – | n/a: no input besides the path | |
| U | Anon works | H1 | `200`. U2 in X-02. |

#### T-USR-02 `GET /users/{username}/playlists`

Auth: – · Covers: USR-03 · Data: `owner`, fixture playlists

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Public playlists only | anon, `/users/{owner}/playlists` | `200`, paged. Contains `pl_public`; doesn't contain `pl_private` or `pl_shared`. Every item has `visibility` `public`. |
| H2 | Even for the owner | as owner | Same as H1: private playlists aren't listed here. |
| N1 | Unknown user | `/users/{missing}/playlists` | `404 not_found` |
| I1 | Paging out of range | `?limit=0` | `422` |
| E1 | No public playlists | `/users/{fresh}/playlists` | `200`, `items` `[]` |
| U | Anon works | H1 | `200` |

#### T-USR-03 `GET /users/{username}/favorites`

Auth: – · Covers: G-02 · Data: `owner` (favorites `pl_public`), `fresh`

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | A user's favorites | anon, `/users/{owner}/favorites` | `200`. `items` contains `pl_public` with `owner`, `visibility` `public`, `favorited_at`. At most 5 items; not paged. |
| H2 | Sort by name | as fresh with 3 favorites named `c`, `A`, `b`; `?sort=name` | Order: `A`, `b`, `c` |
| N1 | Unknown user | `/users/{missing}/favorites` | `404 not_found` |
| I1 | Unknown sort | `?sort=bogus` | `422 invalid_sort` |
| E1 | No favorites | `/users/{fresh}/favorites` | `200`, `items` `[]` |
| U | Anon works | H1 | `200` |

#### T-USR-04 `GET /users/{username}/followers`

Auth: – · Covers: USR-04 · Data: editor, then stranger, follow owner (run setup)

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Who follows a user | anon, `/users/{owner}/followers` | `200`, paged. Contains stranger and editor, stranger first (newest first). |
| N1 | Unknown user | `/users/{missing}/followers` | `404 not_found` |
| I1 | Paging out of range | `?limit=101` | `422` |
| E1 | No followers | `/users/{fresh}/followers` | `200`, `items` `[]` |
| U | Anon works | H1 | `200` |

#### T-USR-05 `GET /users/{username}/following`

Auth: – · Covers: USR-04 · Data: as T-USR-04

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Whom a user follows | anon, `/users/{stranger}/following` | `200`, contains owner. |
| N1 | Unknown user | `/users/{missing}/following` | `404 not_found` |
| I1 | Paging out of range | `?offset=-1` | `422` |
| E1 | Follows nobody | `/users/{fresh}/following` | `200`, `items` `[]` |
| U | Anon works | H1 | `200` |

### 9.4 Playlists

#### T-PL-01 `POST /playlists` (create)

Auth: ✓ · Covers: PL-02 to PL-05, PL-21, G-03, G-04, G-10 · Data: `owner`, `fresh`, `{t1}`…`{t3}`, `{t_many}`

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Create with tracks | as owner, `{ "name": "Sunday {run}", "description": "Coffee and vinyl.", "track_ids": [{t1}, {t2}, {t3}] }` | `201`, `Location: /api/v1/playlists/<id>`, `ETag`. Body: `visibility` `private`, `share_token` (a UUID), `owner.username` `{owner}`, `track_count` 3, `follower_count` 0, `is_collaborative` false. `GET /playlists/<id>/tracks` lists `{t1}`, `{t2}`, `{t3}` in that order. |
| H2 | Name only | `{ "name": "Empty {run}" }` | `201`, `track_count` 0 |
| H3 | Empty track list is allowed | `track_ids`: `[]` | `201`, `track_count` 0 |
| I1 | Visibility can't be chosen | `visibility`: `public` | `422 visibility_follows_favorites` |
| I2 | Unknown track | `track_ids`: `[{missing_id}]` | `422 unknown_track`; the caller's `owned_playlist_count` is unchanged (nothing was created). |
| I3 | Track ID not positive | `track_ids`: `[0]`, `[-1]` | `422`, field `track_ids` |
| I4 | Too long or bad URL | `name` 121 characters; `description` 2001; `cover_url` `ftp://x` | `422`, the field named |
| I5 | Wrong type | `track_ids`: `"abc"` | `400 bad_request` |
| I6 | Malformed JSON | | `400 bad_request` |
| L1 | More than 20 tracks | `track_ids`: 21 of `{t_many}` | `422 playlist_full` |
| L2 | 21st owned playlist (P3) | as fresh, create 20, then one more | `422 playlist_limit_reached`; the 20 exist. |
| E1 | Empty object | `{}` | `422 validation_failed`, field `name` |
| E2 | Blank name | `name`: `""`, `"   "` | `422`, field `name` |
| E3 | No body | | `400 bad_request` |
| U1 | No token | anon | `401 unauthorized` |

#### T-PL-02 `GET /playlists/{id}`

Auth: – / ✓ · Covers: PL-06 to PL-09, ROLE-09 to ROLE-17 · Data: fixture playlists

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Public playlist, anon | anon, `/playlists/{pl_public}` | `200`, `ETag`. Body has the PL-07 fields; `visibility` `public`; no `my_access`, no `share_token`. |
| H2 | Owner sees the share token | as owner, `/playlists/{pl_private}` | `200`, `share_token` present, `my_access` `{ can_view: true, can_edit: true, is_following: false }` |
| H3 | Viewer opens a private playlist | as viewer, `/playlists/{pl_shared}` | `200`, `my_access.can_edit` false, no `share_token` |
| H4 | Editor | as editor, `/playlists/{pl_shared}` | `200`, `my_access.can_edit` true, no `share_token` |
| H5 | `is_following` | as owner, `/playlists/{pl_public}` | `my_access.is_following` true |
| N2 | Private, anon | anon, `/playlists/{pl_private}` | `404` (not `403`) |
| N2b | Private, stranger | as stranger, `/playlists/{pl_private}` | `404` |
| N1 | Unknown ID | `/playlists/{missing_id}` | `404 not_found` |
| I1 | Wrong type | `/playlists/abc` | `400 bad_request` |
| E | – | n/a | |
| U | Anon works on public | H1 | `200` |

#### T-PL-03 `PATCH /playlists/{id}` (edit details)

Auth: owner · Covers: PL-10 to PL-12, PL-23, PL-25, G-11 · Data: `pl_fresh` owned by owner, editor as editor

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Rename and describe | as owner, `If-Match: {etag}`, `{ "name": "Road Trip {run}", "description": "Add yours!" }` | `200` with the playlist, new values, `ETag`. `GET` shows them. |
| H2 | Without `If-Match` | as owner, no `If-Match` | `200` (`If-Match` is checked only when sent: [D-T-02](#11-design-vs-implementation)) |
| H3 | `null` clears the description | `{ "description": null }` | `200`, `description` null |
| I1 | Visibility can't be changed | `{ "visibility": "private" }` | `422 visibility_follows_favorites` |
| I2 | Too long, bad URL | `name` 121 characters; `cover_url` `ftp://x` | `422`, the field named |
| I3 | Malformed JSON | | `400 bad_request` |
| I4 | Wrong type in path | `/playlists/abc` | `400 bad_request` |
| P1 | Stale version | `If-Match: {stale}` | `412 precondition_failed`; nothing changed |
| P3 | Weak tag | `If-Match: W/{etag}` | `412` |
| F1 | Editor can't edit details | as editor | `403 forbidden` |
| N2 | Stranger, private | as stranger | `404` |
| N1 | Unknown ID | `/playlists/{missing_id}` | `404 not_found` |
| E1 | Blank name | `name`: `""` | `422`, field `name` |
| E2 | No body | | `400 bad_request` |
| U1 | No token | anon | `401 unauthorized` |

#### T-PL-04 `DELETE /playlists/{id}`

Auth: owner · Covers: PL-14 · Data: `pl_fresh` owned by owner, made public by the owner's favorite, favorited by a `fresh` user, editor as editor

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Delete | as owner | `204`. `GET /playlists/<id>` → `404`; not in owner's `/me/playlists`; not in `/users/{fresh}/favorites`; fresh's `favorite_count` is 0 (D-13: deleting removes it from everyone's favorites). |
| H2 | With a current `If-Match` | `If-Match: {etag}` | `204` |
| P1 | Stale version | `If-Match: {stale}` | `412`; the playlist still exists |
| F1 | Editor can't delete | as editor | `403 forbidden` |
| F1b | Stranger, public playlist | as stranger | `403 forbidden` |
| N2 | Stranger, private playlist | as stranger, on `pl_private` | `404` |
| N1 | Unknown ID | `/playlists/{missing_id}` | `404 not_found` |
| I1 | Wrong type | `/playlists/abc` | `400 bad_request` |
| E | – | n/a: no body | |
| U1 | No token | anon | `401 unauthorized` |

#### T-PL-05 `GET /playlists/random`

Auth: – / ✓ · Covers: G-06 · Data: `pl_public`, `stranger`

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Random public playlists, anon | anon, `?limit=5` | `200`. At most 5 items, each `visibility` `public`. No `total`. |
| H2 | Excludes the caller's own and favorites | as owner, `?limit=100` | `pl_public` isn't in the list (it's the owner's). |
| H3 | Other users' public playlists | as stranger, `?limit=100` | Contains `pl_public` (dev has few public playlists, so 100 returns them all). |
| H4 | `exclude` | as stranger, `?limit=100&exclude={pl_public}` | `pl_public` isn't in the list. |
| H5 | Default limit | anon, no parameters | At most 12 items. |
| I1 | Limit out of range | `?limit=0`, `?limit=101` | `422` |
| I2 | Wrong type | `?limit=abc`, `?exclude=abc` | `400 bad_request` |
| E | Empty `exclude` | `?exclude=` | `200` |
| U | Anon works | H1 | `200` |

#### T-PL-06 `GET /playlists/shared/{share_token}`

Auth: – · Covers: PL-15 to PL-17 · Data: `pl_public` and `pl_private` share tokens (read as owner)

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Open by share link | anon, `pl_public`'s token | `200`, the same body as `GET /playlists/{pl_public}` without `share_token`. |
| N1 | Private playlist's link is refused | anon, `pl_private`'s token | `404` (PL-17) |
| N1b | Unknown token | a random UUID | `404 not_found` |
| I1 | Malformed token | `/playlists/shared/abc` | `404` (PL-16) |
| E | – | n/a | |
| U | Anon works | H1 | `200` |

#### T-PL-07 `POST /playlists/{id}/share-token` (new link)

Auth: owner · Covers: PL-19 · Data: `pl_fresh` owned by owner, made public, editor as editor

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Rotate the link | as owner | `200`, `{ "share_token": <uuid> }` different from the old one. The old token → `404` on `/playlists/shared/…`; the new one → `200`. |
| F1 | Editor can't rotate | as editor | `403 forbidden` |
| N2 | Stranger, private playlist | as stranger, `pl_private` | `404` |
| N1 | Unknown ID | `{missing_id}` | `404 not_found` |
| I1 | Wrong type | `/playlists/abc/share-token` | `400 bad_request` |
| E | – | n/a: no body | |
| U1 | No token | anon | `401 unauthorized` |

#### T-PL-08 `POST /playlists/{id}/copy`

Auth: ✓ · Covers: PL-20, G-04 · Data: `pl_public`, `pl_private`, `stranger`, `fresh`

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Copy a public playlist | as stranger, no body | `201`, `Location`. New `playlist_id`, `name` `Shown {run}`, `owner.username` `{stranger}`, `visibility` `private`, the same tracks in the same order. |
| H2 | Copy with a new name | `{ "name": "My copy {run}" }` | `201`, `name` `My copy {run}` |
| H3 | Owner copies own private playlist | as owner, `pl_private` | `201` |
| N2 | Private playlist of someone else | as stranger, `pl_private` | `404` |
| N1 | Unknown ID | `{missing_id}` | `404 not_found` |
| I1 | Name too long | 121 characters | `422`, field `name` |
| I2 | Malformed JSON | | `400 bad_request` |
| L1 | Caller already owns 20 (P3) | as fresh with 20 playlists | `422 playlist_limit_reached` |
| L2 | Source over 20 tracks | as fresh, copy `oscargm`'s public *Beatles* (looked up by owner and name, [Q-T-06](#12-open-questions)) | `422 playlist_full` |
| E1 | Empty name | `{ "name": "" }` | `422`, field `name` |
| U1 | No token | anon | `401 unauthorized` |

### 9.5 Playlist tracks

Every write needs `If-Match` (otherwise `428`) and the owner or editor role. Each write case uses its own `pl_fresh` owned by owner, with editor as editor and viewer as viewer, holding `{t1}`, `{t2}`, `{t3}` at positions 1–3. After every successful write, assert that positions are `1..n` with no gaps (PLT-12) and that the `ETag` changed.

#### T-PLT-01 `GET /playlists/{id}/tracks`

Auth: – / ✓ · Covers: PLT-03, PLT-04, GEN-11 · Data: fixture playlists

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Entries in order, anon | anon, `/playlists/{pl_public}/tracks` | `200`: `playlist_id`, `version`, `items` with positions 1, 2, 3 and tracks `{t1}`, `{t2}`, `{t3}`. Each entry has `position`, `added_at`, `added_by.username` `{owner}`, `track` with `track_id`, `name`, `duration_ms`, `duration`, `artists`, `album`. No `is_liked`. |
| H2 | `is_liked` with a token | as fresh after liking `{t1}` | `is_liked` true on `{t1}`, false on the others |
| H3 | Paging | `?limit=2` | 2 items, `total` 3 |
| H4 | Keyset cursor | `?after_position=1` | First item has position 2 |
| H5 | Viewer opens private entries | as viewer, `pl_shared` | `200` |
| N2 | Private, anon or stranger | `pl_private` | `404` |
| N1 | Unknown ID | `{missing_id}` | `404 not_found` |
| I1 | Wrong type | `/playlists/abc/tracks`; `?after_position=abc` | `400 bad_request` |
| I2 | Out of range | `?after_position=-1`; `?limit=0` | `422` |
| E1 | Empty playlist | a new playlist with no tracks | `200`, `items` `[]`, `total` 0 |
| U | Anon works on public | H1 | `200` |

#### T-PLT-02 `GET /playlists/shared/{share_token}/tracks`

Auth: – · Covers: PL-18

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Entries by share link | anon, `pl_public`'s token | `200`, the same items as T-PLT-01 H1 |
| N1 | Private playlist's link | `pl_private`'s token | `404` |
| N1b | Unknown token | a random UUID | `404` |
| I1 | Malformed token | `abc` | `404` |
| E | – | n/a | |
| U | Anon works | H1 | `200` |

#### T-PLT-03 `POST /playlists/{id}/tracks` (add)

Auth: owner, editor · Covers: PLT-02, PLT-05 to PLT-08, G-03 · Data: `pl_fresh`

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Append | as owner, `If-Match: {etag}`, `{ "track_ids": [{t4}] }` | `201`, new `ETag`. `added` `[{ position: 4, track_id: {t4}, added_by: {owner} }]`, `version`. Entries are `{t1}`, `{t2}`, `{t3}`, `{t4}`. |
| H2 | Insert at a position | `{ "track_ids": [{t4}, {t5}], "position": 2 }` | `201`. Order: `{t1}`, `{t4}`, `{t5}`, `{t2}`, `{t3}`. |
| H3 | Editor adds | as editor | `201`, `added_by` `{editor}` |
| H4 | The same track twice | `{ "track_ids": [{t1}] }` | `201`: a playlist can hold a track more than once (PLT-01). |
| P2 | No `If-Match` | | `428 precondition_required` |
| P1 | Stale version | `If-Match: {stale}` | `412`; nothing added |
| P3 | Weak tag | `If-Match: W/{etag}` | `412` |
| F1 | Viewer can't add | as viewer | `403 forbidden` |
| F1b | Stranger, public playlist | as stranger, on a public `pl_fresh` | `403 forbidden` |
| N2 | Stranger, private playlist | as stranger | `404` |
| N1 | Unknown playlist | `{missing_id}` | `404 not_found` |
| I1 | Unknown track | `track_ids`: `[{missing_id}]` | `422 unknown_track` |
| I2 | Position past the end | `position`: 5 (playlist has 3) | `422 invalid_position` |
| I3 | Not positive | `track_ids`: `[0]`; `position`: 0 | `422` |
| I4 | Wrong type | `track_ids`: `"abc"` | `400 bad_request` |
| I5 | Malformed JSON | | `400 bad_request` |
| L1 | Playlist would pass 20 | Playlist with 20 tracks (`{t_many}`), add 1 | `422 playlist_full`, `details[0].field` `track_ids`; `version` unchanged |
| L2 | Partly fits: nothing is added | Playlist with 18, add 3 | `422 playlist_full`; still 18 entries |
| L3 | More than 20 in one request | `track_ids`: 21 IDs | `422` |
| E1 | Empty object | `{}` | `422`, field `track_ids` |
| E2 | Empty list | `track_ids`: `[]` | `422`, field `track_ids` |
| E3 | No body | | `400 bad_request` |
| U1 | No token | anon | `401 unauthorized` |

#### T-PLT-04 `POST /playlists/{id}/tracks/move` (reorder)

Auth: owner, editor · Covers: PLT-09, PLT-12, PLT-14 · Data: `pl_fresh` with `{t1}`…`{t5}`

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Move up | as owner, `If-Match: {etag}`, `{ "from": 5, "to": 2 }` | `200`, new version. Order: `{t1}`, `{t5}`, `{t2}`, `{t3}`, `{t4}`. |
| H2 | Move down | `{ "from": 1, "to": 3 }` | Order: `{t2}`, `{t3}`, `{t1}`, `{t4}`, `{t5}` |
| H3 | Editor moves | as editor | `200` |
| H4 | Same position | `{ "from": 2, "to": 2 }` | `200`, order unchanged |
| P2 | No `If-Match` | | `428` |
| P1 | Stale version | `If-Match: {stale}` | `412` |
| F1 | Viewer can't move | as viewer | `403 forbidden` |
| N2 | Stranger, private | as stranger | `404` |
| N1 | Unknown playlist | `{missing_id}` | `404` |
| I1 | No entry at `from` | `{ "from": 9, "to": 1 }` | `422 invalid_position`, field `from` |
| I2 | `to` out of range | `{ "from": 1, "to": 9 }` | `422 invalid_position`, field `to` |
| I3 | Not positive | `from`: 0 | `422` |
| I4 | Wrong type, malformed | `from`: `"x"`; malformed JSON | `400 bad_request` |
| E1 | Empty object | `{}` | `422`, fields `from` and `to` |
| E2 | No body | | `400 bad_request` |
| U1 | No token | anon | `401 unauthorized` |

#### T-PLT-05 `DELETE /playlists/{id}/tracks/{position}` (remove one entry)

Auth: owner, editor · Covers: PLT-10, PLT-12, PLT-13 · Data: `pl_fresh`

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Remove the first entry | as owner, `If-Match: {etag}`, `/tracks/1` | `200`, `{ "removed": { "position": 1, "track_id": {t1} }, "version": … }`. Entries: `{t2}` at 1, `{t3}` at 2. |
| H2 | Editor removes | as editor, `/tracks/3` | `200` |
| P2 | No `If-Match` | | `428` |
| P1 | Stale version | `If-Match: {stale}` | `412` |
| F1 | Viewer can't remove | as viewer | `403 forbidden` |
| N2 | Stranger, private | as stranger | `404` |
| N1 | No entry at that position | `/tracks/9` | `404 not_found` |
| N1b | Unknown playlist | `{missing_id}` | `404` |
| I1 | Wrong type | `/tracks/abc` | `400 bad_request` |
| E | – | n/a: no body | |
| U1 | No token | anon | `401 unauthorized` |

#### T-PLT-06 `DELETE /playlists/{id}/tracks?track_id=` (remove every occurrence)

Auth: owner, editor · Covers: PLT-11, PLT-12 · Data: `pl_fresh` with `{t1}`, `{t2}`, `{t1}`, `{t3}`

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Remove both occurrences | as owner, `If-Match: {etag}`, `?track_id={t1}` | `200`, `{ "removed": 2, "version": … }`. Entries: `{t2}` at 1, `{t3}` at 2. |
| H2 | Track not in the playlist | `?track_id={t5}` | `200`, `removed` 0 ([Q-T-03](#12-open-questions)) |
| P2 | No `If-Match` | | `428` |
| P1 | Stale version | `If-Match: {stale}` | `412` |
| F1 | Viewer can't remove | as viewer | `403 forbidden` |
| N2 | Stranger, private | as stranger | `404` |
| I1 | Wrong type | `?track_id=abc` | `400 bad_request` |
| I2 | Not positive | `?track_id=0` | `422` |
| E1 | Empty parameter | `?track_id=` | `400 bad_request` |
| U1 | No token | anon | `401 unauthorized` |

### 9.6 Collaborators

#### T-COL-01 `GET /playlists/{id}/collaborators`

Auth: owner, collaborators · Covers: COL-01 · Data: `pl_shared`, `pl_public`

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Owner lists collaborators | as owner, `pl_shared` | `200`. Items: `{editor}` with `role` `editor`, `{viewer}` with `role` `viewer`, each with `display_name` and `added_at`. |
| H2 | Collaborators can list them | as editor; as viewer | `200`, same items |
| F1 | Stranger on a public playlist | as stranger, `pl_public` | `403 forbidden` |
| N2 | Stranger on a private playlist | as stranger, `pl_shared` | `404` |
| N1 | Unknown playlist | `{missing_id}` | `404` |
| I1 | Wrong type | `/playlists/abc/collaborators` | `400 bad_request` |
| E1 | No collaborators | as owner, `pl_private` | `200`, `items` `[]` |
| U1 | No token | anon | `401 unauthorized` |

#### T-COL-02 `PUT /playlists/{id}/collaborators/{username}` (add or change role)

Auth: owner · Covers: COL-02 to COL-05 · Data: `pl_fresh` owned by owner, editor as editor

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Add a viewer | as owner, `/collaborators/{stranger}`, `{ "role": "viewer" }` | `201`. `GET …/collaborators` lists stranger as viewer. Stranger can now `GET` the private playlist. |
| H2 | Change the role | same again with `{ "role": "editor" }` | `200`, role `editor` |
| H3 | Same role again | `{ "role": "editor" }` | `200` |
| I1 | Invalid role | `role`: `owner`; `admin` | `422` |
| I2 | The owner can't be a collaborator | `/collaborators/{owner}` | `422 owner_as_collaborator` |
| I3 | Malformed JSON | | `400 bad_request` |
| N1 | Unknown user | `/collaborators/{missing}` | `404 not_found` |
| N1b | Unknown playlist | `{missing_id}` | `404` |
| F1 | Editor can't add | as editor | `403 forbidden` |
| N2 | Stranger, private | as stranger | `404` |
| E1 | Empty object / blank role | `{}`; `role`: `""` | `422`, field `role` |
| E2 | No body | | `400 bad_request` |
| U1 | No token | anon | `401 unauthorized` |

#### T-COL-03 `DELETE /playlists/{id}/collaborators/{username}`

Auth: owner, or the collaborator themselves · Covers: COL-06, COL-07 · Data: `pl_fresh` owned by owner, editor as editor, viewer as viewer

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Owner removes a collaborator | as owner, `/collaborators/{viewer}` | `204`. Not listed any more; viewer's `GET` of the private playlist → `404`. |
| H2 | A collaborator leaves | as editor, `/collaborators/{editor}` | `204` |
| H3 | Their entries stay | editor adds `{t4}`, then is removed | The entry stays with `added_by` `{editor}` (COL-07). |
| F1 | Editor removes someone else | as editor, `/collaborators/{viewer}` | `403 forbidden` |
| N1 | Unknown user | `/collaborators/{missing}` | `404 not_found` |
| N1b | User isn't a collaborator | `/collaborators/{stranger}` | `204`, nothing changes ([Q-T-04](#12-open-questions)) |
| N2 | Stranger, private | as stranger | `404` |
| I1 | Wrong type | `/playlists/abc/collaborators/{viewer}` | `400 bad_request` |
| E | – | n/a: no body | |
| U1 | No token | anon | `401 unauthorized` |

### 9.7 Library

Every library test runs as `fresh`, so the lists start empty.

#### T-LIB-01 `GET /me/tracks`

Auth: ✓ · Covers: LIB-03, GEN-11, GEN-12

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Liked tracks, newest first | like `{t1}`, then `{t2}` | `200`, items `{t2}`, `{t1}`, each with `saved_at` and `track` |
| H2 | Keyset cursor | `?before=<saved_at of {t2}>&before_id={t2}` | Only `{t1}` |
| I1 | Bad cursor | `?before=yesterday` | `400 bad_request` |
| I2 | Paging out of range | `?limit=0` | `422` |
| E1 | Nothing liked | | `200`, `items` `[]`, `total` 0 |
| U1 | No token | anon | `401 unauthorized` |

#### T-LIB-02 `PUT /me/tracks/{track_id}` (like)

Auth: ✓ · Covers: LIB-01, LIB-02

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Like | `/me/tracks/{t1}` | `204`. `contains?ids={t1}` → true |
| H2 | Idempotent | the same again | `204`; `/me/tracks` lists `{t1}` once |
| N1 | Unknown track | `/me/tracks/{missing_id}` | `404 not_found` |
| I1 | Wrong type | `/me/tracks/abc` | `400 bad_request` |
| E | – | n/a: no body | |
| U1 | No token | anon | `401 unauthorized` |

#### T-LIB-03 `DELETE /me/tracks/{track_id}` (unlike)

Auth: ✓ · Covers: LIB-01

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Unlike | after liking `{t1}` | `204`; `contains?ids={t1}` → false |
| H2 | Idempotent | a track that isn't liked | `204` |
| N1 | Unknown track | `{missing_id}` | `404 not_found` |
| I1 | Wrong type | `/me/tracks/abc` | `400 bad_request` |
| E | – | n/a | |
| U1 | No token | anon | `401 unauthorized` |

#### T-LIB-04 `GET /me/tracks/contains?ids=`

Auth: ✓ · Covers: LIB-04, LIB-05

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Liked or not, per ID | after liking `{t1}`: `?ids={t1},{t2},{t3}` | `200`, `{ "{t1}": true, "{t2}": false, "{t3}": false }` |
| H2 | Unknown IDs answer false | `?ids={missing_id}` | `200`, `{ "{missing_id}": false }` |
| I1 | Wrong type | `?ids=abc` | `400 bad_request` |
| I2 | Not positive | `?ids=0` | `422` |
| I3 | Too many | 101 IDs | `422` |
| E1 | Empty or missing | `?ids=`; no `ids` | `422` when empty, `400` when missing |
| U1 | No token | anon | `401 unauthorized` |

#### T-LIB-05 `GET /me/albums`

Auth: ✓ · Covers: LIB-06

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Saved albums | after saving `{album_id}` | `200`, an `album_summary` card for Abbey Road with `saved_at` |
| I1 | Paging out of range | `?limit=101` | `422` |
| E1 | Nothing saved | | `200`, `items` `[]` |
| U1 | No token | anon | `401 unauthorized` |

#### T-LIB-06 `PUT /me/albums/{album_id}` (save)

Auth: ✓ · Covers: LIB-06

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Save an album | `/me/albums/{album_id}` | `204`. `GET /albums/{album_id}` as fresh → `is_saved_by_me` true |
| H2 | Idempotent | the same again | `204` |
| N1 | Unknown album | `{missing_id}` | `404 not_found` |
| I1 | Wrong type | `/me/albums/abc` | `400 bad_request` |
| E | – | n/a | |
| U1 | No token | anon | `401 unauthorized` |

#### T-LIB-07 `DELETE /me/albums/{album_id}`

Auth: ✓ · Covers: LIB-06

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Remove a saved album | after H1 of T-LIB-06 | `204`; `is_saved_by_me` false |
| H2 | Idempotent | an album that isn't saved | `204` |
| N1 | Unknown album | `{missing_id}` | `404 not_found` |
| I1 | Wrong type | `/me/albums/abc` | `400 bad_request` |
| E | – | n/a | |
| U1 | No token | anon | `401 unauthorized` |

### 9.8 Follows and favorites

A favorite is a playlist follow. Favorite tests run as `fresh` users with their own playlists, so the 5-favorite limit and visibility changes don't touch shared fixtures.

#### T-FOL-01 `PUT /me/following/playlists/{id}` (favorite)

Auth: ✓ · Covers: FOL-01, FOL-07, G-01, G-01b, G-10, DB-01 to DB-03 · Data: `fresh` with a new private playlist `P`; `pl_public`; `pl_private`

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Favorite your own private playlist | as fresh, `/me/following/playlists/{P}` | `200`, `{ "playlist_id": P, "is_favorite": true, "visibility": "public", "follower_count": 1, "my_favorite_count": 1 }`. Anon `GET /playlists/{P}` → `200`. |
| H2 | Idempotent | the same again | `200`, `follower_count` and `my_favorite_count` unchanged |
| H3 | Favorite someone else's public playlist | as fresh, `pl_public` | `200`, `is_favorite` true. Unfavorite afterwards. |
| H4 | Replace a favorite at the limit (P3) | as fresh with 5 favorites (5 own playlists), a 6th own playlist `Q`: `PUT …/{Q}` with `{ "replaces": <one of the 5> }` | `200` for Q, plus `replaced` `{ playlist_id, visibility: "private", follower_count: 0 }`; `my_favorite_count` stays 5. |
| L1 | Sixth favorite (P3) | as fresh with 5 favorites, `PUT …/{Q}` without a body | `422 favorite_limit_reached`; Q stays private |
| N2 | Someone else's private playlist | as fresh, `pl_private` | `404` |
| N1 | Unknown playlist | `{missing_id}` | `404 not_found` |
| N1b | `replaces` isn't a favorite | `{ "replaces": {pl_private} }` | `404`; nothing changed |
| I1 | Wrong type | `/me/following/playlists/abc`; `{ "replaces": "x" }` | `400 bad_request` |
| I2 | `replaces` not positive | `{ "replaces": 0 }` | `422` |
| E1 | Empty object | `{}` | `200`: the same as no body |
| U1 | No token | anon | `401 unauthorized` |

#### T-FOL-02 `DELETE /me/following/playlists/{id}` (unfavorite)

Auth: ✓ · Covers: FOL-01, G-01, G-11, D-12 · Data: `fresh` with a favorited own playlist `P`; a second fresh user `fresh2`

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Last favorite makes it private | as fresh, `…/{P}` | `200`, `is_favorite` false, `visibility` `private`, `follower_count` 0. Anon `GET /playlists/{P}` → `404`. |
| H2 | Stays public while others keep it | P favorited by fresh and fresh2; fresh (the owner) unfavorites | `200`, `visibility` `public`, `follower_count` 1. P is still in `/users/{fresh2}/favorites`. |
| H3 | The last non-owner favorite goes | after H2, fresh2 unfavorites | `200`, `visibility` `private`; fresh2's `GET /playlists/{P}` → `404` |
| H4 | Idempotent | not a favorite | `200`, `is_favorite` false |
| N1 | Unknown playlist | `{missing_id}` | `404` ([Q-T-02](#12-open-questions)) |
| I1 | Wrong type | `/me/following/playlists/abc` | `400 bad_request` |
| E | – | n/a | |
| U1 | No token | anon | `401 unauthorized` |

#### T-FOL-03 `PUT /me/following/artists/{slug}`

Auth: ✓ · Covers: FOL-02, FOL-04, FOL-05 · Data: `fresh`

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Follow an artist | `/me/following/artists/{band2}` | `204`. `GET /artists/{band2}` as fresh → `is_followed_by_me` true |
| H2 | Counter goes up once (P3, `serial`) | read `follower_count`, follow twice | `follower_count` + 1 |
| H3 | Idempotent | the same again | `204` |
| N1 | Unknown artist | `/me/following/artists/{missing}` | `404 not_found` |
| I / E | – | n/a: the slug is the only input | |
| U1 | No token | anon | `401 unauthorized` |

#### T-FOL-04 `DELETE /me/following/artists/{slug}`

Auth: ✓ · Covers: FOL-02, FOL-04 · Data: `fresh` following `{band2}`

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Unfollow | `…/artists/{band2}` | `204`; `is_followed_by_me` false |
| H2 | Idempotent | not followed | `204` |
| N1 | Unknown artist | `{missing}` | `404 not_found` |
| I / E | – | n/a | |
| U1 | No token | anon | `401 unauthorized` |

#### T-FOL-05 `PUT /me/following/users/{username}`

Auth: ✓ · Covers: FOL-03 to FOL-06 · Data: `fresh`, `owner`

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Follow a user | as fresh, `…/users/{owner}` | `204`. `/users/{owner}/followers` contains fresh; `GET /users/{fresh}` → `following_count` 1. |
| H2 | Idempotent | the same again | `204`, `following_count` still 1 |
| I1 | Follow yourself | `…/users/{fresh}` | `422 cannot_follow_self` |
| N1 | Unknown user | `{missing}` | `404 not_found` |
| E | – | n/a | |
| U1 | No token | anon | `401 unauthorized` |

#### T-FOL-06 `DELETE /me/following/users/{username}`

Auth: ✓ · Covers: FOL-03, FOL-04 · Data: fresh following owner

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Unfollow | `…/users/{owner}` | `204`; fresh's `following_count` 0 |
| H2 | Idempotent | not followed | `204` |
| N1 | Unknown user | `{missing}` | `404 not_found` |
| I / E | – | n/a | |
| U1 | No token | anon | `401 unauthorized` |

#### T-FOL-07 `GET /me/following/artists`

Auth: ✓ · Covers: FOL-08 · Data: `fresh`

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Followed artists | after following `{band}` and `{band2}` | `200`, both listed |
| I1 | Paging out of range | `?limit=0` | `422` |
| E1 | None | a new fresh user | `200`, `items` `[]` |
| U1 | No token | anon | `401 unauthorized` |

#### T-FOL-08 `GET /me/following/playlists`

Auth: ✓ · Covers: FOL-08, G-02 · Data: `fresh` with favorites named `c`, `A`, `b` (favorited in that order)

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Favorites, oldest first by default | | `200`: `c`, `A`, `b`. At most 5 items. |
| H2 | Sort by name | `?sort=name` | `A`, `b`, `c` |
| I1 | Unknown sort | `?sort=bogus` | `422 invalid_sort` |
| E1 | No favorites | a new fresh user | `200`, `items` `[]` |
| U1 | No token | anon | `401 unauthorized` |

#### T-FOL-09 `GET /playlists/{id}/followers`

Auth: – / ✓ · Covers: FOL-09 · Data: `pl_public` (owner favorites it), `pl_private`

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Followers of a public playlist | anon, `pl_public` | `200`, contains `{owner}` |
| N2 | Private playlist | anon or stranger, `pl_private` | `404` |
| N1 | Unknown playlist | `{missing_id}` | `404` |
| I1 | Wrong type | `/playlists/abc/followers` | `400 bad_request` |
| I2 | Paging out of range | `?limit=101` | `422` |
| E1 | No followers | as owner, `pl_private` | `200`, `items` `[]` |
| U | Anon works on public | H1 | `200` |

### 9.9 Catalog

All catalog endpoints are public and read-only. "Anon works" is each endpoint's H1; U2 is in [X-02](#10-cross-cutting-tests).

#### T-CAT-01 `GET /artists`

Covers: CAT-01

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | List artists | anon | `200`, paged, sorted by name (accent- and case-insensitive) |
| H2 | Filter by type and country | `?type=group&country=GB` | Contains The Beatles; every item `artist_type` `group`, `country_code` `GB` |
| H3 | Sort by followers | `?sort=followers` | `follower_count` is non-increasing |
| I1 | Country not two letters | `?country=GBR` | `422` |
| I2 | Unknown sort | `?sort=bogus` | `422` |
| I3 | Unknown type | `?type=bogus` | `422` or `200` with `[]` ([Q-T-05](#12-open-questions)) |
| I4 | Paging out of range | `?limit=101` | `422` |
| E1 | Empty filter | `?country=` | `422` |

#### T-CAT-02 `GET /artists/{slug}`

Covers: CAT-02, CAT-17

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Artist page | anon, `/artists/{band}` | `200`: `name` The Beatles, `artist_type` `group`, `country_code` `GB`, `formed_year` 1960, `disbanded_year` 1970, `album_count`, `track_count`, `follower_count`. No `is_followed_by_me`. |
| H2 | With a token | as fresh | `is_followed_by_me` false |
| N1 | Unknown slug | `/artists/{missing}` | `404 not_found` |
| E | – | n/a | |

#### T-CAT-03 `GET /artists/{slug}/albums`

Covers: CAT-03

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Discography | anon, `/artists/{band}/albums` | `200`. Contains `abbey-road` with `role` `main`. Ordered by `release_date`, nulls last. |
| H2 | Filter by type | `?type=studio` | Every item `album_type` `studio` |
| N1 | Unknown artist | `{missing}` | `404 not_found` |
| I1 | Unknown type | `?type=bogus` | `422` or `200` with `[]` (Q-T-05) |

#### T-CAT-04 `GET /artists/{slug}/members`

Covers: CAT-04, CAT-05

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Band line-up, one row per stint | anon, `/artists/{band2}/members` | `200`. Richard Wright appears twice: 1965–1979 and 1987–2008. Each row has `person_id`, `name`, `roles`, `joined_year`, `left_year`. |
| H2 | Solo artist | `/artists/{solo}/members` | One item: the person José José |
| N1 | Unknown artist | `{missing}` | `404 not_found` |

#### T-CAT-05 `GET /artists/{slug}/albums/{album_slug}`

Covers: CAT-06, CAT-07

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Album by URL | anon, `/artists/{band}/albums/{album_slug}` | `200`: `album_id` `{album_id}`, `title` Abbey Road, `release_date` `1969-09-26`, `album_type` `studio`, `label.name` Apple, `artist.slug` `the-beatles`, `artists`, `genres`, `track_count`. |
| N1 | Unknown album slug | `/artists/{band}/albums/{missing}` | `404` |
| N1b | Album of another artist | `/artists/{band2}/albums/{album_slug}` | `404` |
| N1c | Unknown artist | `/artists/{missing}/albums/{album_slug}` | `404` |

#### T-CAT-06 `GET /albums/{id}`

Covers: CAT-06, CAT-17

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Album by ID | anon, `/albums/{album_id}` | `200`, the same body as T-CAT-05 H1. No `is_saved_by_me`. |
| H2 | With a token | as fresh after saving it | `is_saved_by_me` true |
| N1 | Unknown ID | `{missing_id}` | `404 not_found` |
| I1 | Wrong type | `/albums/abc` | `400 bad_request` |

#### T-CAT-07 `GET /albums/{id}/tracks`

Covers: CAT-08

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Track listing | anon, `/albums/{album_id}/tracks` | `200`. Ordered by `disc_number`, `track_number`. First item *Come Together*. `total` equals the album's `track_count`. Each item has `track_id`, `name`, `duration`, `composer`, `song_id`. |
| N1 | Unknown album | `{missing_id}` | `404` |
| I1 | Wrong type | `/albums/abc/tracks` | `400 bad_request` |

#### T-CAT-08 `GET /tracks?q=` (song search)

Covers: G-12, DB-08

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Search by artist name | anon, `?q=daft punk` | `200`: `query` `daft punk`, `items`, `limit`, `offset`, `total` ≥ 1. Every item has `track_id`, `name`, `duration_ms`, `duration`, `artists`, `album`, `score`; Daft Punk is in `artists` or the album or name matches. |
| H2 | Search by album title | `?q=abbey road` | Contains `{t1}` |
| H3 | Accent-insensitive | `?q=jose jose` | Contains tracks by José José |
| H4 | Paging | `?q=the&limit=2&offset=2` | 2 items; `total` > 2 |
| H5 | `is_liked` with a token | as fresh after liking `{t1}`, `?q=come together` | `{t1}` has `is_liked` true |
| E1 | One character | `?q=a` | `422 query_too_short` |
| E2 | Empty or blank | `?q=`; `?q=%20%20` | `422` |
| I1 | Too long | 101 characters | `422` |
| I2 | Paging out of range | `?q=daft&limit=0` | `422` |
| H6 | No match | `?q=zzqqxx{run}` | `200`, `items` `[]`, `total` 0 |

#### T-CAT-09 `GET /tracks/random`

Covers: G-05, DB-06

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Random tracks | anon | `200`, 20 items with distinct `track_id`, each a full track card. No `total`. |
| H2 | Limit | `?limit=5` | 5 items |
| H3 | Exclude | `?limit=50&exclude={t1},{t2}` | Neither `{t1}` nor `{t2}` in the items |
| H4 | `is_liked` with a token | as fresh | `is_liked` present on every item |
| I1 | Limit out of range | `?limit=0`; `?limit=101` | `422` |
| I2 | Wrong type | `?limit=abc`; `?exclude=abc` | `400 bad_request` |
| E1 | Empty exclude | `?exclude=` | `200` |

#### T-CAT-10 `GET /tracks/{id}`

Covers: CAT-09

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Track details | anon, `/tracks/{t2}` | `200`: *Something*, its song, album Abbey Road, artist, `composer` contains George Harrison |
| N1 | Unknown track | `{missing_id}` | `404` |
| I1 | Wrong type | `/tracks/abc` | `400 bad_request` |

#### T-CAT-11 `GET /songs/{id}`

Covers: CAT-10, CAT-12

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Song with credits | anon, `/songs/{song_id}` | `200`: `title` Something, `credits` contains George Harrison with `role` `writer` |
| N1 | Unknown song | `{missing_id}` | `404` |
| I1 | Wrong type | `/songs/abc` | `400 bad_request` |

#### T-CAT-12 `GET /songs/{id}/recordings`

Covers: CAT-11

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Every recording | anon, `/songs/{song_id}/recordings` | `200`: `song` with `credits`, `items` contains `{t2}` with `album_title` Abbey Road and `release_year` 1969 |
| N1 | Unknown song | `{missing_id}` | `404` |
| I1 | Wrong type | `/songs/abc/recordings` | `400 bad_request` |

#### T-CAT-13 `GET /people/{id}`

Covers: CAT-13

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Person page | anon, `/people/{person_id}` | `200`: George Harrison; bands contain The Beatles; songwriting credits contain *Something* |
| N1 | Unknown person | `{missing_id}` | `404` |
| I1 | Wrong type | `/people/abc` | `400 bad_request` |

#### T-CAT-14 `GET /genres`

Covers: CAT-14

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Genre tree | anon | `200`, an array of root genres, each with `genre_id`, `name`, `children` (nested the same way). `Rock` is a root. No genre appears twice. |
| I / E / N | – | n/a: no input | |

#### T-CAT-15 `GET /genres/{id}/albums`

Covers: CAT-15

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Albums in a genre and its subgenres | anon, `/genres/{genre_id}/albums` | `200`, contains Abbey Road |
| H2 | Primary genre only | `?primary_only=true` | A subset of H1 (`total` ≤ H1's) |
| N1 | Unknown genre | `{missing_id}` | `404` |
| I1 | Wrong type | `/genres/abc/albums`; `?primary_only=maybe` | `400 bad_request` |

#### T-CAT-16 `GET /labels/{slug}`

Covers: CAT-16

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Label with its albums | anon, `/labels/{label_slug}` | `200`: `name` Apple, albums contain Abbey Road |
| N1 | Unknown label | `{missing}` | `404` |

### 9.10 Search

#### T-SRC-01 `GET /search?q=`

Auth: – · Covers: SRC-01 to SRC-05

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Search everything | anon, `?q=come together` | `200`: `query`, `items` with `kind`, `id`, `name`, `context`, `score`; contains a `song` and a `track` named *Come Together*. |
| H2 | Filter by kind | `?q=come together&types=song` | Every item `kind` `song` |
| H3 | Accent-insensitive | `?q=jose` | Contains an `artist` José José |
| H4 | `slug` on artists | `?q=beatles&types=artist` | The Beatles item has `slug` `the-beatles` |
| H5 | Public playlists only | `?q={run}&types=playlist` | Contains `Shown {run}`; not `Hidden {run}` or `Shared {run}` |
| H6 | Limit | `?q=the&limit=3` | At most 3 items |
| I1 | Unknown kind | `?types=bogus` | `422 invalid_type` |
| I2 | Too long | `q` 101 characters | `422` |
| I3 | Limit out of range | `?limit=0`; `?limit=101` | `422` |
| E1 | Blank | `?q=`; `?q=%20` | `422` |
| E2 | Missing | no `q` | `400 bad_request` |
| U | Anon works | H1 | `200` |

### 9.11 Reference data

#### T-REF-01 `GET /reference/{name}`

Auth: – · Covers: REF-01 to REF-03

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Every list (parameterized) | anon, each of `countries`, `artist-types`, `album-types`, `artist-roles`, `credit-roles`, `playlist-visibilities`, `playlist-roles` | `200`, a non-empty array of `{ code, description }`; `Cache-Control` has a `max-age` |
| H2 | Known values | `playlist-visibilities`; `playlist-roles` | Codes `public`, `unlisted`, `private`; codes `editor`, `viewer` |
| N1 | Unknown list | `/reference/{missing}` | `404 not_found` |
| I1 | Wrong case | `/reference/COUNTRIES` | `404` |
| E | – | n/a | |
| U | Anon works | H1 | `200` |

### 9.12 Catalog administration (tag `admin`)

Needs a `curator` or `admin` account; the tests use `admin`. They create catalog rows that the API can't delete: names include `{run}` so they're recognizable, and a `make reset` removes them. Run these only on purpose.

#### T-ADM-01 `POST /admin/artists`

Covers: ADM-01, ADM-03, ADM-10, ADM-14

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Create an artist, slug generated | as admin, `{ "name": "Test Artist {run}", "artist_type": "group", "country_code": "MX" }` | `201`, `Location: /api/v1/artists/test-artist-{run}`. `GET` the location → `200`. |
| H2 | A curator can write the catalog (P3) | fresh promoted to `curator` (T-ADMU-01) | `201` |
| C1 | Slug taken | `slug`: `the-beatles` | `409 slug_taken` |
| I1 | Unknown type or country | `artist_type`: `bogus`; `country_code`: `ZZ` | `422` |
| I2 | Disbanded before formed | `formed_year` 2000, `disbanded_year` 1990 | `422` |
| I3 | Bad slug, bad URL | `slug`: `Not A Slug`; `image_url`: `ftp://x` | `422`, the field named |
| E1 | Empty object, blank name | `{}`; `name`: `""` | `422`, field `name` |
| E2 | No body | | `400 bad_request` |
| F1 | Listener | as stranger | `403 forbidden` |
| U1 | No token | anon | `401 unauthorized` |

#### T-ADM-02 `PATCH /admin/artists/{id}`

Covers: ADM-04 · Data: the artist from T-ADM-01 H1

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Rename keeps the slug | `{ "name": "Renamed {run}" }` | `200`, `slug` still `test-artist-{run}` |
| H2 | `slug: null` regenerates it | `{ "slug": null }` | `200`, `slug` `renamed-{run}` |
| N1 | Unknown artist | `{missing_id}` | `404` |
| I1 | Blank name, bad slug | `name`: `""`; `slug`: `Bad Slug` | `422` |
| I2 | Wrong type | `/admin/artists/abc` | `400 bad_request` |
| E1 | No body | | `400 bad_request` |
| F1 | Listener | as stranger | `403 forbidden` |
| U1 | No token | anon | `401 unauthorized` |

#### T-ADM-03 `POST /admin/albums`

Covers: ADM-05, ADM-06, ADM-11 · Data: the artist from T-ADM-01, `{genre_id}`

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Album with artists and genres | `{ "title": "Test Album {run}", "artist_id": <A>, "album_type": "studio", "release_date": "2003-11-17", "artists": [{ "artist_id": <A>, "role": "main" }], "genres": [{ "genre_id": {genre_id}, "is_primary": true }] }` | `201`, `Location: /api/v1/albums/<id>`; `GET` shows both lists |
| I1 | Two primary genres | two genres with `is_primary` true | `422 multiple_primary_genres` |
| I2 | No primary genre | `is_primary` false | `422` (checked at commit) |
| I3 | Unknown artist | `artist_id`: `{missing_id}` | `422` |
| I4 | `release_year` doesn't match `release_date` | `release_year`: 1999 | `422` |
| E1 | Empty `artists` | `artists`: `[]` | `422` |
| E2 | Empty object | `{}` | `422`, fields `title`, `artist_id` |
| F1 | Listener | as stranger | `403 forbidden` |
| U1 | No token | anon | `401 unauthorized` |

#### T-ADM-04 `POST /admin/albums/{id}/tracks`

Covers: ADM-07, ADM-12 · Data: the album from T-ADM-03

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Add tracks | `{ "tracks": [{ "name": "Track {run}", "track_number": 1, "milliseconds": 180000 }] }` | `201`, `items` with the new track. `GET /albums/<id>/tracks` lists it. |
| C1 | Track number taken | the same `disc_number` and `track_number` again | `409` or `422 track_number_taken` |
| I1 | Bad values | `milliseconds`: 0; `isrc`: `bad` | `422`, the field named |
| N1 | Unknown album | `/admin/albums/{missing_id}/tracks` | `404` |
| E1 | Empty list | `tracks`: `[]` | `422` |
| E2 | No body | | `400 bad_request` |
| F1 | Listener | as stranger | `403 forbidden` |
| U1 | No token | anon | `401 unauthorized` |

#### T-ADM-05 `PUT /admin/albums/{id}/genres`

Covers: ADM-09 · Data: the album from T-ADM-03

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Replace the genres | `{ "genres": [{ "genre_id": {genre_id}, "is_primary": true }] }` | `200`; `GET /albums/<id>` shows the set |
| I1 | Not exactly one primary | zero or two `is_primary` | `422` |
| I2 | Unknown genre | `genre_id`: `{missing_id}` | `422` |
| N1 | Unknown album | `{missing_id}` | `404` |
| E1 | Empty object | `{}` | `422`, field `genres` |
| F1 | Listener | as stranger | `403 forbidden` |
| U1 | No token | anon | `401 unauthorized` |

#### T-ADM-06 `POST /admin/songs/{id}/credits`

Covers: ADM-08, ADM-13 · Data: a song created by the tests ([Q-T-07](#12-open-questions))

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Add a credit | `{ "credits": [{ "person_id": {person_id}, "role": "writer" }] }` | `201`, the song with the credit; `composer` of its recordings contains the person's name |
| C1 | Duplicate credit | the same again | `409` or `422 duplicate_credit` |
| I1 | Unknown person or role | `person_id`: `{missing_id}`; `role`: `bogus` | `422` |
| N1 | Unknown song | `{missing_id}` | `404` |
| E1 | Empty list | `credits`: `[]` | `422` |
| F1 | Listener | as stranger | `403 forbidden` |
| U1 | No token | anon | `401 unauthorized` |

#### T-ADMU-01 `PUT /admin/users/{username}/role`

Covers: ADMU-01, ADMU-02, ADMU-05, AUTH-12, ROLE-02 · Data: `fresh`

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Promote to curator | as admin, `/admin/users/{fresh}/role`, `{ "role": "curator" }` | `200`, `{ user_id, username, role: "curator" }`. fresh's **existing** token can now `POST /admin/artists` (the role is read on every request). |
| H2 | Back to listener | `{ "role": "listener" }` | `200`; fresh's `POST /admin/artists` → `403` |
| I1 | Unknown role | `role`: `superuser` | `422` |
| I2 | Own role | `/admin/users/{admin}/role` | `422 cannot_change_own_role` |
| N1 | Unknown user | `{missing}` | `404` |
| E1 | Empty object | `{}` | `422`, field `role` |
| F1 | Curator or listener | as a curator; as stranger | `403 forbidden` |
| U1 | No token | anon | `401 unauthorized` |

#### T-ADMU-02 `PUT /admin/users/{username}/password`

Covers: ADMU-03 to ADMU-05 · Data: `fresh`, logged in

| ID | Case | Request | Expect |
|---|---|---|---|
| H1 | Set a password | as admin, `{ "password": "Reset-pass-{run}" }` | `204`. fresh logs in with the new password; fresh's old refresh token → `401 invalid_grant`. |
| I1 | Too short | 7 characters | `422`, field `password` |
| N1 | Unknown user | `{missing}` | `404` |
| E1 | Empty object | `{}` | `422` |
| F1 | Listener | as stranger | `403 forbidden` |
| U1 | No token | anon | `401 unauthorized` |

---

## 10. Cross-cutting tests

| ID | Case | Request | Expect |
|---|---|---|---|
| X-01 | Bad tokens on every protected endpoint (data-driven over [§8](#8-endpoint-inventory)) | U2 and U3 on each endpoint whose auth isn't `–` | `401 invalid_token`, `WWW-Authenticate` contains `invalid_token`, error envelope |
| X-02 | A bad token on public endpoints (data-driven) | U2 on each endpoint whose auth is `–` | `401 invalid_token` ([Q-T-08](#12-open-questions)) |
| X-03 | Unknown endpoint | `GET /api/v1/nothing-here` | `404 not_found`, envelope |
| X-04 | API version | `/api/v2/artists` → `400 bad_request`; `/api/1/artists` and `/api/1.0/artists` → `200` | GEN-02 |
| X-05 | Wrong method | `PUT /api/v1/artists` | `405 method_not_allowed`, envelope |
| X-06 | Wrong media type | `POST /playlists` with `Content-Type: text/plain` | `415 unsupported_media_type` |
| X-07 | Unacceptable response type | `GET /artists` with `Accept: application/xml` | `406 not_acceptable` |
| X-08 | Paging rules (data-driven over every paged list) | no params; `limit=100`; `limit=0`; `limit=101`; `offset=-1`; `limit=abc` | default `limit` 20, `offset` 0; `100` accepted; `422`, `422`, `422`, `400` |
| X-09 | Expired access token (P3) | Run the API with `APP_JWT_ACCESS_TOKEN_TTL=1m`, wait past expiry, `GET /me` | `401 invalid_token`. Skip unless that configuration is set. |
| X-10 | Compression (P3) | `GET /artists?limit=100` with `Accept-Encoding: gzip` | `Content-Encoding: gzip` (GEN-15) |
| X-11 | CORS (P3) | Preflight `OPTIONS /api/v1/playlists` with `Origin: http://localhost:5173`, `Access-Control-Request-Method: POST`, `Access-Control-Request-Headers: authorization,content-type,if-match` | `Access-Control-Allow-Origin: http://localhost:5173`; the headers are allowed. With `Origin: https://evil.example`, no `Access-Control-Allow-Origin` (SEC-02). |
| X-12 | Error envelope everywhere | Every negative case | Body matches the [error envelope](#error-envelope) (assert it once in a shared helper, not per test) |

## 11. Design vs. implementation

API-Design.md describes the implemented contract, and [REQUIREMENTS.md §24](REQUIREMENTS.md#24-design-vs-implementation) lists where the two still differ. These rows say what the tests expect where that, or the data, matters. A failing test on one of these rows points to a known difference, not necessarily a bug.

| ID | Topic | Difference | Test expects |
|---|---|---|---|
| D-T-01 | Short password at sign-up | API-Design.md says `422 weak_password`; the API answers `422 validation_failed` with `details` on `password` (REQUIREMENTS.md §24). | Status `422` and field `password`; the code is asserted only after the two agree. |
| D-T-02 | `If-Match` on `PATCH` / `DELETE /playlists/{id}` | Optional: checked only when sent. Track-list writes require it (`428`). | As described (T-PL-03 H2, T-PLT-03 P2). |
| D-T-03 | Examples in the design | API-Design.md's examples (ana.garcia, *Road Trip* = playlist 20, Abbey Road = album 359) are illustrative and come from an earlier seed. **The dev seed (db-postgresql-runlist) has `oscargm` with 20 playlists, and since [DB-11](DB-Design.md#db-11-community-seed) (2026-12-02) five listeners named after Spider-Man characters with 13 public playlists, who favorite 6 of `oscargm`'s (so those are public).** None of the design's example users exist; the seed listeners have no password, so tests can't use them as fixtures. | Tests create their own users and playlists, and resolve catalog IDs by slug ([§4](#4-test-data-and-fixtures)). |
| D-T-04 | Seed playlists over the limit | All 20 of `oscargm`'s playlists hold more than 20 tracks; since DB-11, 6 of them are public (*Beatles*, *Hijo de su pin floi*, *Cerati*, *Disclosure*, *Punchis Punchis*, *Música y comfort para volar*). | Read-only: tests may copy one (T-PL-08-L2), never change it. |

## 12. Open questions

Behaviors the contract doesn't state. Each test above uses the expectation shown here until the contract says otherwise; then update the test and close the question.

| ID | Question | Test expects for now |
|---|---|---|
| Q-T-01 | `PATCH /me` with `{}`: `200` unchanged, or `422`? | `200`, unchanged |
| Q-T-02 | ~~Unfavorite a playlist that doesn't exist.~~ Closed 2026-12-01: the API answers `404` for a playlist the caller can't view and never had as a favorite (restapi-spring-runlist README). | `404` |
| Q-T-03 | `DELETE /playlists/{id}/tracks?track_id=` for a track not in the playlist: `200` with `removed` 0, or `404`? Does the version change? | `200`, `removed` 0 |
| Q-T-04 | `DELETE /playlists/{id}/collaborators/{username}` for a user who isn't a collaborator: `404` or `204`? **Answered 2026-12-02: `204`**, as the API does (suites' finding F-07), like the other idempotent deletes. | `204` |
| Q-T-05 | Unknown filter values on catalog lists (`?type=bogus` on `/artists` and `/artists/{slug}/albums`, an unknown `?genre=`): `422`, or `200` with no items? | Either; the test records which. |
| Q-T-06 | `POST /playlists/{id}/copy` of a source over 20 tracks (`422 playlist_full`) can't be reached by a test: the only such playlists are the seed's 20, which are private and owned by `oscargm`, who already owns 20 (so `playlist_limit_reached` may come first). Add a public seed playlist over 20 tracks, or drop the case? **Answered 2026-12-02 by DB-11:** 6 of `oscargm`'s playlists are public and over 20 tracks. Look one up by owner and name (`oscargm`, *Beatles*) and copy it as a fresh user. | T-PL-08-L2: `422 playlist_full` |
| Q-T-07 | `POST /admin/songs/{id}/credits` needs a song the tests own. Does `POST /admin/albums/{id}/tracks` without `song_id` create one? If not, the happy path changes seed data and should only run right after `make reset`. | Uses a song from T-ADM-04 if one is created; otherwise skipped |
| Q-T-08 | ~~Bad token on a public endpoint.~~ Closed 2026-12-01: API-Design.md now says a token that is sent is always checked. | `401 invalid_token` |

---

## 13. Building the suite: Tavern

**Layout** (one YAML file per endpoint, one test per case):

```
api-tests-tavern/
├── pytest.ini                 markers (§7), tavern-global-cfg = common.yaml
├── common.yaml                base_url from BASE_URL, shared variables
├── conftest.py                guard (localhost only), run id, users, playlists, catalog (§4), teardown
├── helpers.py                 error envelope check, position contiguity, ETag compare
└── tests/
    ├── auth/test_auth_01_login.tavern.yaml
    ├── playlists/test_pl_01_create.tavern.yaml
    ├── …
    └── cross/test_x_01_bad_tokens.tavern.yaml   parametrized over the §8 inventory
```

- **Fixtures** are pytest fixtures in `conftest.py`, written with `requests`: session-scoped for `owner`, `editor`, `viewer`, `stranger`, the fixture playlists and the catalog lookups; function-scoped for `fresh` and `pl_fresh`. A Tavern test names them with `usefixtures`, and their return values become format variables (`{owner.token}`, `{catalog.t1}`).
- **Names:** `test_name` starts with the case ID: `T-PL-01-H1 create a playlist with tracks`.
- **Tags:** `marks` holds the category, the priority and the area.
- **Data-driven cases** (X-01, X-02, X-08, T-REF-01 H1) use Tavern's `parametrize` mark.
- **Checks Tavern can't express in YAML** (position order, contiguity, sort order) go in `verify_response_with` functions in `helpers.py`.

```yaml
---
test_name: T-PL-01-H1 create a playlist with tracks
marks:
  - happy
  - p1
  - playlists
  - usefixtures: [owner, catalog, run]
strict:
  - json:off
stages:
  - name: create
    request:
      url: "{base_url}/playlists"
      method: POST
      headers:
        Authorization: "Bearer {owner.token}"
      json:
        name: "Sunday {run}"
        track_ids:
          - !int "{catalog.t1}"
    response:
      status_code: 201
      headers:
        location: !anystr
        etag: !anystr
      json:
        visibility: private
        track_count: 1
        share_token: !anystr
---
test_name: T-PL-01-U1 create without a token
marks: [unauth, p2, playlists]
stages:
  - name: no token
    request:
      url: "{base_url}/playlists"
      method: POST
      json:
        name: "x"
    response:
      status_code: 401
      json:
        error:
          code: unauthorized
          message: !anystr
```

## 14. Building the suite: JUnit 5

**Stack:** JUnit 5, REST Assured, Hamcrest, Jackson; Maven or Gradle.

```
api-tests-junit/
└── src/test/java/…/
    ├── support/
    │   ├── ApiTest.java          base class: base URI from BASE_URL, localhost guard, JSON defaults
    │   ├── TestData.java         run id, users, playlists, catalog (§4); one instance per run
    │   ├── TestDataExtension.java  creates TestData once (root ExtensionContext store), DELETE /me at the end
    │   └── Assertions.java       error envelope, contiguous positions, ETag
    ├── auth/LoginTest.java       T-AUTH-01
    ├── playlists/CreatePlaylistTest.java   T-PL-01
    ├── …
    └── cross/BadTokenTest.java   X-01, X-02: @ParameterizedTest over the §8 inventory
```

- One test class per endpoint (`T-<AREA>-<NN>`), one method per case. `@DisplayName` starts with the case ID.
- `@Tag` for the category, priority and area. Run a selection with `-Dgroups=p1` or `-DexcludedTags=admin`.
- `fresh` users and `pl_fresh` playlists are created in the test method (or a `@BeforeEach`) with helpers on `TestData`.
- Data-driven cases use `@ParameterizedTest` with `@MethodSource` (the endpoint inventory) or `@ValueSource` (reference names).
- Tests can run in parallel (`junit.jupiter.execution.parallel.enabled=true`), except those tagged `serial` (`@ResourceLock("serial")`).

```java
@Tag("playlists")
@ExtendWith(TestDataExtension.class)
class CreatePlaylistTest extends ApiTest {

    @Test
    @Tag("happy") @Tag("p1")
    @DisplayName("T-PL-01-H1 create a playlist with tracks")
    void createsAPrivatePlaylist(TestData data) {
        given().auth().oauth2(data.owner().token())
            .body(Map.of("name", "Sunday " + data.run(), "track_ids", List.of(data.catalog().t1())))
        .when().post("/playlists")
        .then().statusCode(201)
            .header("Location", matchesPattern(".*/api/v1/playlists/\\d+"))
            .header("ETag", matchesPattern("\"\\d+\""))
            .body("visibility", equalTo("private"))
            .body("track_count", equalTo(1))
            .body("share_token", notNullValue());
    }

    @Test
    @Tag("unauth") @Tag("p2")
    @DisplayName("T-PL-01-U1 create without a token")
    void needsAToken() {
        given().body(Map.of("name", "x"))
        .when().post("/playlists")
        .then().statusCode(401)
            .body("error.code", equalTo("unauthorized"));
    }
}
```
