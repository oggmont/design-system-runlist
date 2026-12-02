# DB Design

The database changes behind the web UI ([UI-Design.md](UI-Design.md)) and the API changes it needs ([API-Design.md](API-Design.md), sections marked **(UI)**). This file holds the SQL for each change; the API documents only behavior, and links here for the SQL.

**Status (2026-12-01): implemented.** DB-00 to DB-10 are all in the database project, [db-postgresql-runlist](https://github.com/oggmont/db-postgresql-runlist) (`db/init/01_schema.sql`, folded into the schema rather than kept as migrations), including DB-04's limit of **20 tracks**, and dev and prod run them. Its [data-model.md](https://github.com/oggmont/db-postgresql-runlist/blob/main/docs/data-model.md) describes them as built. The SQL below is the design; where the two differ, the database project's schema is what runs. New changes start here as proposals with the next ID. **DB-11** (community seed data) is the first one since: **applied 2026-12-02**. Each change has an ID (**DB-xx**) that the API spec, the UI spec and the database project refer to.

**Contents**

- [How to use this file](#how-to-use-this-file)
- [Summary of changes](#summary-of-changes)
- [Assumptions about the current schema](#assumptions-about-the-current-schema)
- [DB-00 Prerequisites](#db-00-prerequisites)
- [DB-01 Favorite limit (5 per user)](#db-01-favorite-limit-5-per-user)
- [DB-02 Favoriting your own playlist](#db-02-favoriting-your-own-playlist)
- [DB-03 Visibility follows favorites](#db-03-visibility-follows-favorites)
- [DB-04 Track limit (20 per playlist)](#db-04-track-limit-20-per-playlist)
- [DB-05 Playlist limit (20 per owner)](#db-05-playlist-limit-20-per-owner)
- [DB-06 Random tracks](#db-06-random-tracks)
- [DB-07 Random playlists](#db-07-random-playlists)
- [DB-08 Song search](#db-08-song-search)
- [DB-09 Indexes for "my playlists"](#db-09-indexes-for-my-playlists)
- [DB-10 Auth schema for JWT login (API-owned)](#db-10-auth-schema-for-jwt-login-api-owned)
- [DB-11 Community seed](#db-11-community-seed)
- [Error mapping](#error-mapping)
- [Migration order and rollback](#migration-order-and-rollback)
- [Verification script](#verification-script)
- [Open items](#open-items)

---

## How to use this file

1. **Check the assumptions first.** The SQL uses the table, column and view names that API-Design.md uses. The [Assumptions](#assumptions-about-the-current-schema) table lists the ones the API spec doesn't fully confirm. Check each against the database project's schema and data model (`data-model.md`) before moving anything.
2. **One change, one migration.** Each DB-xx section is self-contained: its objects, its SQL, how to undo it, and how to check it. When the changes move to the database project, each becomes one migration file (or one section of its schema file), in the [order](#migration-order-and-rollback) given below.
3. **Keep names.** Constraint and trigger names (`playlist_follow_limit`, `playlist_track_limit`…) are part of the contract: the API maps errors to HTTP by constraint name (see [Error mapping](#error-mapping)). Renaming one means changing the API's mapping too.
4. **Then update the docs.** After a change moves, mark it as done here, and update the database project's `docs/data-model.md` and `make verify` counts.

---

## Summary of changes

| ID | Change | Kind | Why (UI rule / API gap) | Used by (API) |
|---|---|---|---|---|
| DB-00 | `unaccent` and `pg_trgm` extensions; `immutable_unaccent()` | prerequisite | – | DB-08 |
| DB-01 | At most **5 favorites** per user | trigger | BR-04 / G-01 | `PUT /me/following/playlists/{id}` |
| DB-02 | Owners can favorite their own playlist | check only | BR-05 / G-01b | same |
| DB-03 | **Visibility follows favorites**: `public` while any favorite exists, `private` otherwise; nobody else can change it; new playlists are `private` | triggers, default, data migration | BR-10, BR-12, BR-13, D-10, D-12, D-13 / G-10, G-11 | `POST`, `PATCH /playlists`, follows |
| DB-04 | At most **20 tracks** per playlist (was 100) | trigger | BR-03 / G-03 | `POST /playlists`, `POST /playlists/{id}/tracks`, `/copy` |
| DB-05 | At most **20 owned playlists** per user | trigger | BR-02 / G-04 | `POST /playlists`, `/copy` |
| DB-06 | `random_tracks(limit, exclude)` | function | BR-08 / G-05 | `GET /tracks/random` |
| DB-07 | `random_playlists(user, limit, exclude)` + partial index | function, index | BR-07 / G-06 | `GET /playlists/random` |
| DB-08 | `track_search` materialized view + `search_tracks(q, limit, offset)` | view, function, indexes | D-08 / G-12 | `GET /tracks?q=` |
| DB-09 | Indexes for `last_added_at` and `contains_track` | indexes | BR-09, BR-11 / G-07, G-08 | `GET /me/playlists` |
| DB-10 | `auth` schema: credentials, roles, refresh tokens (JWT login) | reference: owned by the API | D-01, D-11 | `/auth/*`, `POST /users` |
| DB-11 | **Applied 2026-12-02.** Community seed: 5 listeners, 13 public playlists from the existing catalog, 25 favorites (6 on `oscargm`'s playlists) | seed data | BR-07 / G-13 | `GET /playlists/random`, `GET /users/{username}/favorites` |

---

## Assumptions about the current schema

Names taken from API-Design.md. They were checked when DB-00 to DB-10 moved into the database project (DBO-01); check them again for any new change.

| Object | Assumed | Used by | Source in API-Design.md |
|---|---|---|---|
| `app_user` | `user_id int` PK, `username` | DB-01, DB-05 | Account |
| `playlist` | `playlist_id int` PK, `owner_id` → `app_user`, `name`, `visibility` → lookup of visibilities, `follower_count`, `version`, `share_token` | DB-03 to DB-05, DB-07 | Playlists |
| `playlist_track` | `(playlist_id, position)` key, `track_id`, `added_by` (nullable), `added_at` | DB-04, DB-09 | Playlist tracks |
| `playlist_follow` | `(user_id, playlist_id)` key, a timestamp (assumed `followed_at`), `ON DELETE CASCADE` from `playlist` and `app_user` | DB-01 to DB-03 | Follows |
| Follower counter | A trigger on `playlist_follow` keeps `playlist.follower_count` | DB-03 (must not conflict) | Follows |
| `playlist_summary` | A view with `playlist_id`, `owner_id`, `visibility`, … | DB-07 | Playlists |
| `track` | `track_id int` PK, dense IDs (few gaps) | DB-06 | Catalog |
| `track_detail` | A view with `track_id`, `name`, `album_title`, `track_artists text[]` | DB-08 | Catalog |
| Visibility values | `public`, `unlisted`, `private` in a lookup table | DB-03 | Reference data |
| `search_catalog(q, limit)` | Exists; accent-insensitive. DB-08 copies its approach for tracks. | DB-08 | Search |

Two checks matter most:
- **DB-02:** `playlist_follow` must have **no** check that stops an owner from following their own playlist.
- **DB-08:** the real column names in `track_detail` for the album title and the artist names.

---

## DB-00 Prerequisites

```sql
CREATE EXTENSION IF NOT EXISTS unaccent;
CREATE EXTENSION IF NOT EXISTS pg_trgm;

-- unaccent() is STABLE, so it can't be used in an index. This wrapper is safe to mark IMMUTABLE
-- because it names the dictionary explicitly. Reuse the database's own wrapper if it already has one.
CREATE OR REPLACE FUNCTION immutable_unaccent(text) RETURNS text
LANGUAGE sql IMMUTABLE PARALLEL SAFE STRICT
AS $$ SELECT public.unaccent('public.unaccent'::regdictionary, $1) $$;
```

`search_catalog` is already accent-insensitive, so `unaccent` probably exists. `IF NOT EXISTS` makes this safe either way.

---

## DB-01 Favorite limit (5 per user)

A favorite is a `playlist_follow` row. A user has at most 5, counting their own playlists and other people's.

```sql
CREATE OR REPLACE FUNCTION playlist_follow_limit() RETURNS trigger
LANGUAGE plpgsql AS $$
BEGIN
  -- Lock the user's row so two favorites added at the same moment are counted one after the other.
  PERFORM 1 FROM app_user WHERE user_id = NEW.user_id FOR UPDATE;
  IF (SELECT count(*) FROM playlist_follow WHERE user_id = NEW.user_id) >= 5 THEN
    RAISE EXCEPTION 'user % already has 5 favorite playlists', NEW.user_id
      USING ERRCODE = 'check_violation', CONSTRAINT = 'playlist_follow_limit';
  END IF;
  RETURN NEW;
END $$;

CREATE TRIGGER playlist_follow_limit
  BEFORE INSERT ON playlist_follow
  FOR EACH ROW EXECUTE FUNCTION playlist_follow_limit();
```

- **Swap (the UI's Replace dialog):** the API deletes the old row and inserts the new one in one transaction. The delete runs first, so the count is 4 when the insert is checked.
- **Idempotent favorite:** the API inserts with `ON CONFLICT DO NOTHING`. A conflicting row is never inserted, but the `BEFORE INSERT` trigger still runs first. So a user with 5 favorites who favorites one of them again would get the error. The API must check `EXISTS` first and answer `200` without inserting.
- **Existing data:** before creating the trigger, find users who already have more than 5:
  ```sql
  SELECT user_id, count(*) FROM playlist_follow GROUP BY user_id HAVING count(*) > 5;
  ```
  The seed should have none. If any exist, decide which follows to keep before the migration runs.
- **Undo:** `DROP TRIGGER playlist_follow_limit ON playlist_follow; DROP FUNCTION playlist_follow_limit();`

---

## DB-02 Favoriting your own playlist

This needs no new SQL, only a check that nothing forbids it:

```sql
SELECT conname, pg_get_constraintdef(oid)
FROM pg_constraint WHERE conrelid = 'playlist_follow'::regclass;

SELECT tgname FROM pg_trigger WHERE tgrelid = 'playlist_follow'::regclass AND NOT tgisinternal;
```

If a check or trigger compares `user_id` with the playlist's `owner_id`, remove it: favoriting your own playlist is how it becomes public (DB-03). `user_follow_self_check` on `user_follow` is a different table and stays.

---

## DB-03 Visibility follows favorites

The rule (UI decisions D-06, D-10, D-12, D-13):

| The playlist has… | `visibility` |
|---|---|
| at least one `playlist_follow` row (its owner's or anyone's) | `public` |
| none | `private` |

What this means in practice:
- New playlists are `private`.
- The owner unfavoriting their playlist leaves it `public` while others have it.
- Only the last favorite going away makes it `private`.
- The owner can't make a favorited playlist private, except by deleting it.

Discover and search list it for as long as it's `public`.

Four pieces:

**1. The default.** New playlists start private.

```sql
ALTER TABLE playlist ALTER COLUMN visibility SET DEFAULT 'private';
```

**2. Keep `visibility` in step with favorites.**

```sql
CREATE OR REPLACE FUNCTION playlist_visibility_from_favorites() RETURNS trigger
LANGUAGE plpgsql AS $$
DECLARE
  pid    int := coalesce(NEW.playlist_id, OLD.playlist_id);
  wanted text;
BEGIN
  -- Lock the playlist so two favorites removed at the same moment see each other's change.
  -- (In READ COMMITTED each statement below takes a new snapshot after the lock is granted.)
  PERFORM 1 FROM playlist WHERE playlist_id = pid FOR UPDATE;
  IF NOT FOUND THEN
    RETURN NULL;               -- the playlist itself is being deleted (cascade): nothing to do
  END IF;

  wanted := CASE WHEN EXISTS (SELECT 1 FROM playlist_follow WHERE playlist_id = pid)
                 THEN 'public' ELSE 'private' END;

  UPDATE playlist SET visibility = wanted
  WHERE playlist_id = pid AND visibility IS DISTINCT FROM wanted;
  RETURN NULL;
END $$;

CREATE TRIGGER playlist_visibility_from_favorites
  AFTER INSERT OR DELETE ON playlist_follow
  FOR EACH ROW EXECUTE FUNCTION playlist_visibility_from_favorites();
```

**3. Nobody else changes it.** A guard on `playlist` allows visibility changes only from inside a trigger (the one above), and makes every new playlist private:

```sql
CREATE OR REPLACE FUNCTION playlist_visibility_guard() RETURNS trigger
LANGUAGE plpgsql AS $$
BEGIN
  IF TG_OP = 'INSERT' THEN
    NEW.visibility := 'private';                     -- a new playlist has no favorites yet
  ELSIF NEW.visibility IS DISTINCT FROM OLD.visibility AND pg_trigger_depth() < 2 THEN
    RAISE EXCEPTION 'playlist %: visibility follows favorites and can''t be set directly', NEW.playlist_id
      USING ERRCODE = 'check_violation', CONSTRAINT = 'playlist_visibility_derived';
  END IF;
  RETURN NEW;
END $$;

CREATE TRIGGER playlist_visibility_guard
  BEFORE INSERT OR UPDATE OF visibility ON playlist
  FOR EACH ROW EXECUTE FUNCTION playlist_visibility_guard();
```

`pg_trigger_depth()` is 1 for a statement a client sends and 2 for the `UPDATE` that the trigger in step 2 runs. The API also refuses `visibility` in requests (`422 visibility_follows_favorites`), so the guard is a safety net, not the main check.

**4. Migrate existing data.** Run this **before** creating the guard, because the guard would refuse it:

```sql
UPDATE playlist p
SET visibility = CASE WHEN EXISTS (SELECT 1 FROM playlist_follow f WHERE f.playlist_id = p.playlist_id)
                      THEN 'public' ELSE 'private' END;
```

What happens to the seed:
- Playlists without follows become private.
- Unlisted ones become public or private depending on their follows. For example, *Boleros para mamá* (playlist 22) is unlisted in the seed.
- API-Design.md's share-link example then no longer applies to the seed. Share tokens stay in place for a future "share a private playlist" feature.

The seed itself also needs updating: it should insert playlists without a visibility, and let its follows decide.

**Interactions to check:**
- **The follower counter:** its trigger also updates `playlist` (`follower_count`), not `visibility`, so the guard lets it through. Both triggers lock the same row, so they don't deadlock with each other.
- **`playlist.version`:** a visibility change doesn't touch `version`, which counts track-list changes only.
- **`updated_at`:** the trigger that sets `updated_at` will mark a visibility change as an update. That's correct.
- **`DELETE /me`:** a user's deletion cascades to their follows. If they were the last favorite of someone else's playlist, that playlist becomes private. Their own playlists are deleted.
- **Isolation level:** the lock in step 2 is enough under `READ COMMITTED`, PostgreSQL's default. Under `REPEATABLE READ` or `SERIALIZABLE`, a concurrent change gives a serialization error, which the API should retry.

**Undo:** drop both triggers and both functions; put the old default back (`SET DEFAULT 'public'`). The data can't be undone automatically: keep a copy of `(playlist_id, visibility)` from before the migration if you might need it.

---

## DB-04 Track limit (20 per playlist)

```sql
CREATE OR REPLACE FUNCTION playlist_track_limit() RETURNS trigger
LANGUAGE plpgsql AS $$
BEGIN
  PERFORM 1 FROM playlist WHERE playlist_id = NEW.playlist_id FOR UPDATE;   -- one add at a time per playlist
  IF (SELECT count(*) FROM playlist_track WHERE playlist_id = NEW.playlist_id) >= 20 THEN
    RAISE EXCEPTION 'playlist % already has 20 tracks', NEW.playlist_id
      USING ERRCODE = 'check_violation', CONSTRAINT = 'playlist_track_limit';
  END IF;
  RETURN NEW;
END $$;

CREATE TRIGGER playlist_track_limit
  BEFORE INSERT ON playlist_track
  FOR EACH ROW EXECUTE FUNCTION playlist_track_limit();
```

- **What it covers:** it runs per row, so a multi-row insert (`POST /playlists` with `track_ids`, `/copy`, adding several tracks) stops at the 21st row, and the whole statement rolls back. The API checks the count first so it can say how many still fit.
- **Name order:** if the database already has a `BEFORE INSERT` trigger on `playlist_track` (the one that fills in `position` on append), the order doesn't matter: that one sets columns and this one only counts rows. PostgreSQL runs triggers of the same kind in name order.
- **Moves and removals** never insert rows, so they're not affected.
- **Existing data:** the trigger only checks inserts, so a playlist that already holds more than 20 tracks keeps them. Nothing more can be added to it, but its tracks can still be moved and removed. **All 20 seed playlists** (oscargm's Spotify playlists) are such playlists, from 25 to 267 tracks (*Run* is the longest, *Disclosure* the shortest). The seed turns the trigger off while it loads them (`02_data.sql`), and `make verify` excepts them (*at most 20 tracks per playlist, 20 Spotify playlists excepted*). This query lists them: `SELECT playlist_id, count(*) FROM playlist_track GROUP BY 1 HAVING count(*) > 20;` To make the seed obey the limit, trim them instead (DBO-07).
- **Changed 2026-11-11 (100 → 20):** a database that already has the 100-track trigger only needs the `CREATE OR REPLACE FUNCTION` above: the trigger and its name stay the same. To undo this change, run the function again with 100.
- **Undo:** drop the trigger and the function.

---

## DB-05 Playlist limit (20 per owner)

```sql
CREATE OR REPLACE FUNCTION playlist_owner_limit() RETURNS trigger
LANGUAGE plpgsql AS $$
BEGIN
  PERFORM 1 FROM app_user WHERE user_id = NEW.owner_id FOR UPDATE;
  IF (SELECT count(*) FROM playlist WHERE owner_id = NEW.owner_id) >= 20 THEN
    RAISE EXCEPTION 'user % already owns 20 playlists', NEW.owner_id
      USING ERRCODE = 'check_violation', CONSTRAINT = 'playlist_owner_limit';
  END IF;
  RETURN NEW;
END $$;

CREATE TRIGGER playlist_owner_limit
  BEFORE INSERT ON playlist
  FOR EACH ROW EXECUTE FUNCTION playlist_owner_limit();
```

- **Covers** `POST /playlists` and `POST /playlists/{id}/copy`. Playlists don't change owner, so `UPDATE` isn't covered. If ownership transfer is ever added, add `OR UPDATE OF owner_id`.
- **Counts owned playlists only.** Collaborations don't count (UI-Design.md Q-02 default).
- **Existing data:** `SELECT owner_id, count(*) FROM playlist GROUP BY 1 HAVING count(*) > 20;` should return nothing.
- **Undo:** drop the trigger and the function.

---

## DB-06 Random tracks

`ORDER BY random()` over `track` reads the whole table, and the catalog has no size limit. Picking random IDs uses the primary key index instead:

```sql
CREATE OR REPLACE FUNCTION random_tracks(p_limit int DEFAULT 20, p_exclude int[] DEFAULT '{}')
RETURNS SETOF int
LANGUAGE sql VOLATILE AS $$
  WITH bounds AS (SELECT min(track_id) AS lo, max(track_id) AS hi FROM track),
  picks AS (
    SELECT DISTINCT (lo + floor(random() * (hi - lo + 1)))::int AS track_id
    FROM bounds, generate_series(1, greatest(p_limit, 1) * 3)       -- 3× to make up for gaps and exclusions
  )
  SELECT t.track_id
  FROM picks JOIN track t USING (track_id)
  WHERE t.track_id <> ALL (p_exclude)
  LIMIT p_limit
$$;
```

- **Use:** `SELECT td.* FROM random_tracks(20, '{3674,3668}') r(track_id) JOIN track_detail td USING (track_id);`
- **Fair** while track IDs are dense. If the catalog ever has big gaps, the result can come back short: the API then calls again, or switches to `TABLESAMPLE SYSTEM_ROWS` (extension `tsm_system_rows`). That one samples whole disk pages, so its results cluster by album.
- **Undo:** `DROP FUNCTION random_tracks(int, int[]);`

---

## DB-07 Random playlists

Public playlists by other users that the caller hasn't favorited. That includes playlists kept public only by other people's favorites (D-12).

```sql
CREATE OR REPLACE FUNCTION random_playlists(p_user int, p_limit int DEFAULT 12, p_exclude int[] DEFAULT '{}')
RETURNS SETOF int
LANGUAGE sql VOLATILE AS $$
  SELECT p.playlist_id
  FROM playlist p
  WHERE p.visibility = 'public'
    AND p.owner_id IS DISTINCT FROM p_user
    AND p.playlist_id <> ALL (p_exclude)
    AND (p_user IS NULL OR NOT EXISTS (
          SELECT 1 FROM playlist_follow f WHERE f.playlist_id = p.playlist_id AND f.user_id = p_user))
  ORDER BY random()
  LIMIT p_limit
$$;

CREATE INDEX IF NOT EXISTS playlist_public_idx ON playlist (playlist_id) WHERE visibility = 'public';
```

- **Use:** `SELECT ps.* FROM random_playlists(:me, 12, :exclude) r(playlist_id) JOIN playlist_summary ps USING (playlist_id);` With no token, `p_user` is `NULL`.
- **Cost:** every public playlist has at least one favorite, and each user has at most 5. So there are never more than 5 × the number of users, and `ORDER BY random()` over that set stays cheap for a long time.
- **Undo:** drop the function and the index.

---

## DB-08 Song search

The Songs screen searches track names, artist names and album titles, ignoring accents and case (`jose` finds *José José*). `search_catalog` only matches track names for tracks, so tracks get their own search, built on a materialized view:

```sql
CREATE MATERIALIZED VIEW track_search AS
SELECT td.track_id,
       immutable_unaccent(lower(td.name)) AS name_norm,
       immutable_unaccent(lower(concat_ws(' ', td.name,
                                          array_to_string(td.track_artists, ' '),
                                          td.album_title))) AS search_text
FROM track_detail td;

CREATE UNIQUE INDEX track_search_pk   ON track_search (track_id);           -- needed for REFRESH … CONCURRENTLY
CREATE INDEX        track_search_trgm ON track_search USING gin (search_text gin_trgm_ops);
CREATE INDEX        track_search_fts  ON track_search USING gin (to_tsvector('simple', search_text));

CREATE OR REPLACE FUNCTION search_tracks(p_q text, p_limit int DEFAULT 20, p_offset int DEFAULT 0)
RETURNS TABLE (track_id int, score real, total bigint)
LANGUAGE sql STABLE AS $$
  WITH q AS (SELECT immutable_unaccent(lower(btrim(p_q))) AS q),
  hits AS (
    SELECT s.track_id, s.name_norm,
           (CASE WHEN s.name_norm = q.q              THEN 1.0
                 WHEN s.name_norm LIKE q.q || '%'    THEN 0.9
                 WHEN s.name_norm LIKE '%' || q.q || '%' THEN 0.8
                 ELSE 0.5 + 0.3 * word_similarity(q.q, s.search_text)
            END)::real AS score
    FROM track_search s, q
    WHERE length(q.q) >= 2
      AND (s.search_text LIKE '%' || q.q || '%'
           OR to_tsvector('simple', s.search_text) @@ plainto_tsquery('simple', q.q))
  )
  SELECT track_id, score, count(*) OVER () AS total
  FROM hits
  ORDER BY score DESC, name_norm, track_id
  LIMIT p_limit OFFSET p_offset
$$;
```

- **Use:** `SELECT td.*, s.score, s.total FROM search_tracks('daft punk', 20, 0) s JOIN track_detail td USING (track_id) ORDER BY s.score DESC, td.name;`
- **Matching:**
  - A substring anywhere in title, artist or album matches: `punk` finds every Daft Punk track. The trigram index serves `LIKE '%…%'`.
  - Words in any order also match through full text: `punk daft`.
  - Matches in the track's own name rank first.
- **Total:** `total` is the same on every row. The API returns it as the page's `total` ("9 songs match").
- **Fewer than 2 characters** returns nothing. The API answers `422` before calling.
- **Refresh:** the catalog changes only through catalog loads and `/admin` writes. After each one, run `REFRESH MATERIALIZED VIEW CONCURRENTLY track_search;`. The database project's load script should do it at the end; the API's catalog-admin endpoints after a write. If catalog writes become frequent, replace the view with a table kept current by triggers.
- **Check the column names** `name`, `album_title`, `track_artists` against `track_detail` ([Assumptions](#assumptions-about-the-current-schema)).
- **Undo:** `DROP FUNCTION search_tracks(text, int, int); DROP MATERIALIZED VIEW track_search;`

---

## DB-09 Indexes for "my playlists"

`GET /me/playlists` gains `last_added_at` (for the add menu's "Last used") and `contains_track` (for "✓ Added"):

```sql
-- last_added_at: max(added_at) WHERE playlist_id = … AND added_by = :me
CREATE INDEX IF NOT EXISTS playlist_track_added_by_idx ON playlist_track (added_by, playlist_id, added_at DESC);

-- contains_track: EXISTS (… WHERE playlist_id = … AND track_id = :track)
CREATE INDEX IF NOT EXISTS playlist_track_track_idx ON playlist_track (track_id, playlist_id);
```

The query the API runs, for reference:

```sql
SELECT ps.*,
       la.last_added_at,
       EXISTS (SELECT 1 FROM playlist_track pt
               WHERE pt.playlist_id = ps.playlist_id AND pt.track_id = :contains_track) AS contains_track,
       EXISTS (SELECT 1 FROM playlist_follow f
               WHERE f.playlist_id = ps.playlist_id AND f.user_id = :me)               AS is_favorite
FROM playlist_summary ps
LEFT JOIN LATERAL (SELECT max(added_at) AS last_added_at FROM playlist_track
                   WHERE playlist_id = ps.playlist_id AND added_by = :me) la ON true
WHERE ps.owner_id = :me                                   -- ?role=owner
ORDER BY immutable_unaccent(lower(ps.name));              -- ?sort=name
```

- The foreign key on `playlist_track.track_id` may already have an index. If so, skip the second one.
- **Undo:** drop the indexes.

---

## DB-10 Auth schema for JWT login (API-owned)

Login uses **JWT** (UI decision D-11). This section is a **reference**: the `auth` schema belongs to the API (restapi-spring-runlist), which creates it with its own Flyway migrations (the database project's `01_schema.sql` creates the same tables, so a fresh database has them), and the music schema (`public`) never holds passwords. It's listed here so the database project knows the schema exists and doesn't touch it.

| What | Where | Notes |
|---|---|---|
| **Access token** (JWT) | **Not stored.** Signed by the API with HMAC-SHA256 (`HS256`), valid 15 minutes. | Claims: `iss`, `aud`, `sub` (= `app_user.auth_subject`), `iat`, `nbf`, `exp`, `jti`, `preferred_username`, `role`. The signing secret is API configuration, never in the database. |
| **Credentials** | `auth.user_account`: one row per `app_user`, with the bcrypt password hash (delegating `{id}` prefix) and the role (`listener`, `curator`, `admin` → `auth.role`). | Deleting the `app_user` deletes it (cascade). An account without a password (the seed users) can't log in. |
| **Refresh tokens** | `auth.refresh_token`: opaque, 32 random bytes, stored **only as a SHA-256 hash**, single-use, 14 days. Each row has a token family (one per login), its user, issue and expiry times, and when it was used or revoked. | Reusing a used token revokes its family. A daily job deletes rows that expired more than a day ago. |

Shape, for orientation only. The API's migrations are the source of truth:

```sql
CREATE SCHEMA auth;
CREATE TABLE auth.role (code text PRIMARY KEY);                 -- listener, curator, admin
CREATE TABLE auth.user_account (
  user_id       int  PRIMARY KEY REFERENCES public.app_user ON DELETE CASCADE,
  password_hash text,                                           -- null: can't log in
  role          text NOT NULL DEFAULT 'listener' REFERENCES auth.role,
  updated_at    timestamptz NOT NULL DEFAULT now()
);
CREATE TABLE auth.refresh_token (
  refresh_token_id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  user_id    int         NOT NULL REFERENCES public.app_user ON DELETE CASCADE,
  family_id  uuid        NOT NULL,
  token_hash bytea       NOT NULL UNIQUE,                       -- sha256(token)
  issued_at  timestamptz NOT NULL DEFAULT now(),
  expires_at timestamptz NOT NULL,
  used_at    timestamptz,
  revoked_at timestamptz
);
CREATE INDEX ON auth.refresh_token (family_id);
CREATE INDEX ON auth.refresh_token (expires_at);
```

The seed itself holds the super user: `oscargm` (user 1) in `app_user`, with role `admin` in `auth.user_account` and no password, which the API sets from its configuration. Accounts signed up through the API add rows to both tables, so `make verify`'s `app_user` count (1) only holds on a fresh database.

---

## DB-11 Community seed

**Status: applied 2026-12-02** to dev and prod, and part of db-postgresql-runlist's seed (section 6 of `db/init/02_data.sql`). No schema change: seed data only.

**Why.** Discover (S6) and Home's *Playlists to discover* (S3) show public playlists owned by other people (BR-07). Before DB-11 the seed had one user, `oscargm`, whose 20 playlists were private because the Spotify export has no favorites (DBO-03). So on a fresh database, and in prod, Discover was empty for `oscargm`, and anyone who signed up found nothing to discover and no profile to visit.

**What it adds:**

- **5 listeners named after Spider-Man characters** (decided 2026-12-02, instead of the design's example people and instead of labelling them as samples): `peter.parker` (Peter Parker), `mj.watson` (Mary Jane Watson), `miles.morales` (Miles Morales), `ned.leeds` (Ned Leeds), `gwen.stacy` (Gwen Stacy), all `US`, each with a short bio in character. Email `<username>@example.com` marks them as seed rows. Each gets an `auth.user_account` row with role `listener` and **no password**, so nobody can log in as them.
- **13 playlists**, 2 or 3 per listener, 12 to 16 songs each (under the 20-song limit, so the trigger stays on), no song twice in one playlist (BR-11): *Road Trip*, *Sobremesa* (MJ); *Space Rock*, *Night Drive*, *Fab Four Deep Cuts* (Peter); *Boleros*, *Mexican 80s*, *Rock en tu idioma* (Miles); *Coding Focus*, *Tokyo Commute* (Ned); *Indie Night*, *Festival Mainstage*, *Sunday Morning* (Gwen).
- **25 favorites**, 5 per listener: their own playlists, each other's, and **six of `oscargm`'s** (*Beatles*, *Hijo de su pin floi*, *Cerati*, *Disclosure*, *Punchis Punchis*, *Música y comfort para volar*; decided 2026-12-02, DBO-08). Every new playlist has at least one favorite, so all 13 are public, and the six of `oscargm`'s become public too: 19 public playlists in all. Those six hold more than 20 songs, so other people now see what a grandfathered playlist looks like.
- **No new songs.** Every entry is a track already in the catalog, looked up by artist slug, album title and track name (IDs change between seeds). A missing one stops the load and lists itself.

**Safe on a live database.** The script only adds. It stops if a real account (one whose email isn't the seed's `@example.com`) already holds one of the five usernames. It skips users and playlists that already exist, and adds songs only to the playlists it created in the same run, so running it twice changes nothing. Favorites are inserted with `WHERE NOT EXISTS`, not `ON CONFLICT`, because the favorite-limit trigger runs before `ON CONFLICT`. A favorite of an `oscargm` playlist that was renamed or deleted is skipped.

```sql
BEGIN;

-- The five listeners. email @example.com marks them as seed rows.
CREATE TEMP TABLE community_user (username, display_name, country_code, bio) ON COMMIT DROP AS
VALUES
    ('peter.parker',  'Peter Parker',     'US', 'Science nerd. Pink Floyd on the subway.'),
    ('mj.watson',     'Mary Jane Watson', 'US', 'Face it, tiger: road trips and boleros.'),
    ('miles.morales', 'Miles Morales',    'US', 'Brooklyn. Mom''s boleros, my own beats.'),
    ('ned.leeds',     'Ned Leeds',        'US', 'Guy in the chair. Headphones on.'),
    ('gwen.stacy',    'Gwen Stacy',       'US', 'Drummer. Indie nights, festival mornings.');

-- Stop if a real account already holds one of these usernames.
DO $$
BEGIN
    IF EXISTS (SELECT 1 FROM app_user u JOIN community_user c USING (username)
               WHERE u.email <> c.username || '@example.com') THEN
        RAISE EXCEPTION 'DB-11: a community username belongs to a real account';
    END IF;
END $$;

INSERT INTO app_user (username, display_name, email, country_code, bio)
SELECT username, display_name, username || '@example.com', country_code, bio
FROM community_user
ON CONFLICT DO NOTHING;

-- Listeners with no password: they can't log in.
INSERT INTO auth.user_account (user_id, role)
SELECT u.user_id, 'listener'
FROM app_user u JOIN community_user c USING (username)
ON CONFLICT DO NOTHING;

-- Playlists, at most 20 songs each
CREATE TEMP TABLE community_playlist (owner, name, description) ON COMMIT DROP AS
VALUES
    ('mj.watson',      'Road Trip',          'Windows down, all the way to the coast.'),
    ('mj.watson',      'Sobremesa',          'Long lunches that turn into dinner.'),
    ('peter.parker',   'Space Rock',         'Pink Floyd and the bands who looked up.'),
    ('peter.parker',   'Night Drive',        'Neon, synths and an empty highway.'),
    ('peter.parker',   'Fab Four Deep Cuts', 'The Beatles, no singles allowed.'),
    ('miles.morales',  'Boleros',            'Para la sobremesa del domingo.'),
    ('miles.morales',  'Mexican 80s',        'Cassettes from my dad''s glovebox.'),
    ('miles.morales',  'Rock en tu idioma',  'De Buenos Aires a Guadalajara.'),
    ('ned.leeds',      'Coding Focus',       'Long tracks, few words.'),
    ('ned.leeds',      'Tokyo Commute',      'Twelve stops, zero small talk.'),
    ('gwen.stacy',     'Indie Night',        'Guitars until the bar closes.'),
    ('gwen.stacy',     'Festival Mainstage', 'Hands up for the drop.'),
    ('gwen.stacy',     'Sunday Morning',     'Coffee, sun on the floor, nowhere to be.');

-- Only playlists that don't exist yet; remember which ones are new.
CREATE TEMP TABLE community_new (playlist_id INT, name TEXT) ON COMMIT DROP;
WITH ins AS (
    INSERT INTO playlist (name, description, owner_id)
    SELECT p.name, p.description, u.user_id
    FROM community_playlist p
    JOIN app_user u ON u.username = p.owner
    WHERE NOT EXISTS (SELECT 1 FROM playlist x WHERE x.owner_id = u.user_id AND x.name = p.name)
    RETURNING playlist_id, name
)
INSERT INTO community_new SELECT playlist_id, name FROM ins;

-- Songs by artist slug, album title and track name (IDs change between seeds)
CREATE TEMP TABLE community_entry (playlist TEXT, ord INT, artist TEXT, album TEXT, track TEXT, track_id INT) ON COMMIT DROP;
INSERT INTO community_entry (playlist, ord, artist, album, track) VALUES
    ('Road Trip', 1, 'soda-stereo', 'Me Verás Volver (Hits & Más)', 'Persiana Americana'),
    ('Road Trip', 2, 'cafe-tacvba', 'Re', 'La ingrata'),
    ('Road Trip', 3, 'the-killers', 'Hot Fuss', 'Mr. Brightside'),
    ('Road Trip', 4, 'queen', 'Jazz', 'Don''t Stop Me Now'),
    ('Road Trip', 5, 'zoe', 'Memo Rex Commander y el Corazón Atómico de la Vía Láctea', 'No Me Destruyas'),
    ('Road Trip', 6, 'santana', 'Ultimate Santana', 'Oye Como Va'),
    ('Road Trip', 7, 'coldplay', 'Viva La Vida or Death and All His Friends', 'Viva La Vida'),
    ('Road Trip', 8, 'the-rolling-stones', 'Brown Sugar', 'Brown Sugar'),
    ('Road Trip', 9, 'jamiroquai', 'Travelling Without Moving (Remastered)', 'Cosmic Girl'),
    ('Road Trip', 10, 'gorillaz', 'Demon Days', 'Feel Good Inc.'),
    ('Road Trip', 11, 'molotov', 'Dance And Dense Denso', 'Frijolero'),
    ('Road Trip', 12, 'daft-punk', 'Random Access Memories', 'Get Lucky'),
    ('Road Trip', 13, 'led-zeppelin', 'Led Zeppelin II (Remaster)', 'Whole Lotta Love (Remaster)'),
    ('Road Trip', 14, 'portugal-the-man', 'Woodstock', 'Feel It Still'),
    ('Road Trip', 15, 'the-beatles', 'Abbey Road', 'Here Comes the Sun'),
    ('Road Trip', 16, 'soda-stereo', 'Me Verás Volver (Hits & Más)', 'De Música Ligera'),

    ('Sobremesa', 1, 'natalia-lafourcade', 'Hasta la Raíz (Edición Especial)', 'Hasta la Raíz'),
    ('Sobremesa', 2, 'jorge-drexler', 'Amar la trama', 'La trama y el desenlace'),
    ('Sobremesa', 3, 'cafe-tacvba', 'Avalancha de éxitos', 'Ojalá que llueva café'),
    ('Sobremesa', 4, 'juan-gabriel', 'Los Dúo', 'Se Me Olvidó Otra Vez'),
    ('Sobremesa', 5, 'natalia-lafourcade', 'Hasta la Raíz (Edición Especial)', 'Nunca Es Suficiente'),
    ('Sobremesa', 6, 'mark-ronson', 'Version', 'Valerie (feat. Amy Winehouse) (Version Revisited)'),
    ('Sobremesa', 7, 'santana', 'Ultimate Santana', 'Samba Pa Ti'),
    ('Sobremesa', 8, 'cafe-tacvba', 'Cuatro Caminos', 'Eres'),
    ('Sobremesa', 9, 'natalia-lafourcade', 'Mujer Divina - Homenaje a Agustín Lara', 'Oración Caribe (with Jorge Drexler)'),
    ('Sobremesa', 10, 'zoe', 'Memo Rex Commander y el Corazón Atómico de la Vía Láctea', 'Paula'),
    ('Sobremesa', 11, 'los-angeles-azules', 'Cómo Te Voy a Olvidar ¡Edición de Súper Lujo!', 'El Listón de Tu Pelo'),
    ('Sobremesa', 12, 'lyle-ritz', 'A Night of Ukulele Jazz/Live At McCabe''s', 'Fly Me To The Moon'),

    ('Space Rock', 1, 'pink-floyd', 'The Piper at the Gates of Dawn', 'Astronomy Domine'),
    ('Space Rock', 2, 'pink-floyd', 'The Piper at the Gates of Dawn', 'Interstellar Overdrive'),
    ('Space Rock', 3, 'pink-floyd', 'A Saucerful of Secrets', 'Set the Controls for the Heart of the Sun'),
    ('Space Rock', 4, 'pink-floyd', 'Meddle', 'One of These Days'),
    ('Space Rock', 5, 'pink-floyd', 'Meddle', 'Echoes'),
    ('Space Rock', 6, 'pink-floyd', 'The Dark Side of the Moon', 'Time'),
    ('Space Rock', 7, 'pink-floyd', 'The Dark Side of the Moon', 'Eclipse'),
    ('Space Rock', 8, 'pink-floyd', 'Wish You Were Here', 'Shine On You Crazy Diamond (Parts I–V)'),
    ('Space Rock', 9, 'pink-floyd', 'Wish You Were Here', 'Welcome to the Machine'),
    ('Space Rock', 10, 'pink-floyd', 'Animals', 'Dogs'),
    ('Space Rock', 11, 'pink-floyd', 'The Division Bell', 'Marooned'),
    ('Space Rock', 12, 'muse', 'Black Holes and Revelations', 'Knights of Cydonia'),
    ('Space Rock', 13, 'jimi-hendrix', 'Axis: Bold As Love', 'Little Wing'),
    ('Space Rock', 14, 'radiohead', 'OK Computer', 'Subterranean Homesick Alien'),
    ('Space Rock', 15, 'the-beatles', 'Revolver', 'Tomorrow Never Knows'),

    ('Night Drive', 1, 'daft-punk', 'Random Access Memories', 'Instant Crush'),
    ('Night Drive', 2, 'tame-impala', 'Currents', 'The Less I Know The Better'),
    ('Night Drive', 3, 'arctic-monkeys', 'AM', 'Do I Wanna Know?'),
    ('Night Drive', 4, 'daft-punk', 'Discovery', 'Digital Love'),
    ('Night Drive', 5, 'gorillaz', 'Plastic Beach', 'On Melancholy Hill'),
    ('Night Drive', 6, 'jamiroquai', 'High Times: Singles 1992-2006', 'Virtual Insanity'),
    ('Night Drive', 7, 'disclosure', 'Settle (Special Edition)', 'Latch'),
    ('Night Drive', 8, 'the-strokes', 'Angles', 'Under Cover of Darkness'),
    ('Night Drive', 9, 'radiohead', 'In Rainbows', 'Nude'),
    ('Night Drive', 10, 'calvin-harris', '18 Months', 'Feel So Close (Radio Edit)'),
    ('Night Drive', 11, 'coldplay', 'X&Y', 'Speed of Sound'),
    ('Night Drive', 12, 'the-killers', 'Day & Age (Bonus Tracks)', 'Human'),
    ('Night Drive', 13, 'daft-punk', 'TRON: Legacy', 'Derezzed'),
    ('Night Drive', 14, 'daft-punk', 'Random Access Memories', 'Giorgio by Moroder'),

    ('Fab Four Deep Cuts', 1, 'the-beatles', 'Rubber Soul', 'Girl'),
    ('Fab Four Deep Cuts', 2, 'the-beatles', 'Revolver', 'And Your Bird Can Sing'),
    ('Fab Four Deep Cuts', 3, 'the-beatles', 'Help!', 'I''ve Just Seen a Face'),
    ('Fab Four Deep Cuts', 4, 'the-beatles', 'A Hard Day''s Night', 'Things We Said Today'),
    ('Fab Four Deep Cuts', 5, 'the-beatles', 'The Beatles', 'Dear Prudence'),
    ('Fab Four Deep Cuts', 6, 'the-beatles', 'Revolver', 'For No One'),
    ('Fab Four Deep Cuts', 7, 'the-beatles', 'Beatles for Sale', 'I''ll Follow the Sun'),
    ('Fab Four Deep Cuts', 8, 'the-beatles', 'Rubber Soul', 'I''m Looking Through You'),
    ('Fab Four Deep Cuts', 9, 'the-beatles', 'Sgt. Pepper''s Lonely Hearts Club Band', 'Getting Better'),
    ('Fab Four Deep Cuts', 10, 'the-beatles', 'Revolver', 'She Said She Said'),
    ('Fab Four Deep Cuts', 11, 'the-beatles', 'The Beatles', 'Martha My Dear'),
    ('Fab Four Deep Cuts', 12, 'the-beatles', 'Abbey Road', 'Because'),
    ('Fab Four Deep Cuts', 13, 'the-beatles', 'Abbey Road', 'Sun King'),
    ('Fab Four Deep Cuts', 14, 'the-beatles', 'The Beatles', 'Julia'),
    ('Fab Four Deep Cuts', 15, 'the-beatles', 'Let It Be', 'Two of Us'),
    ('Fab Four Deep Cuts', 16, 'the-beatles', 'Let It Be', 'I''ve Got a Feeling'),

    ('Boleros', 1, 'jose-jose', 'El triste', 'El triste'),
    ('Boleros', 2, 'los-angeles-negros', 'Clásicos Latinos', 'Y Volveré (Remastered 1994)'),
    ('Boleros', 3, 'natalia-lafourcade', 'Mujer Divina - Homenaje a Agustín Lara', 'Piensa en Mí (with Vicentico)'),
    ('Boleros', 4, 'jose-jose', 'José José', 'Contigo en la Distancia'),
    ('Boleros', 5, 'juan-gabriel', 'Los Dúo', 'Abrázame Muy Fuerte'),
    ('Boleros', 6, 'los-angeles-negros', 'A Tu Recuerdo', 'A Tu Recuerdo'),
    ('Boleros', 7, 'natalia-lafourcade', 'Mujer Divina - Homenaje a Agustín Lara', 'Farolito (with Gilberto Gil)'),
    ('Boleros', 8, 'jose-jose', 'Sinfónico', 'La Nave del Olvido'),
    ('Boleros', 9, 'cafe-tacvba', 'Avalancha de éxitos', 'Como te extraño mi amor'),
    ('Boleros', 10, 'los-angeles-negros', 'Serie De Oro', 'Déjenme Si Estoy Llorando'),
    ('Boleros', 11, 'natalia-lafourcade', 'Mujer Divina - Homenaje a Agustín Lara', 'Imposible (with León Larregui)'),
    ('Boleros', 12, 'jose-jose', 'Secretos', 'He renunciado a ti'),
    ('Boleros', 13, 'juan-gabriel', 'Los Dúo', 'Hasta Que Te Conocí'),
    ('Boleros', 14, 'natalia-lafourcade', 'Mujer Divina - Homenaje a Agustín Lara', 'María Bonita'),

    ('Mexican 80s', 1, 'jose-jose', 'Amor Amor', 'Amor, Amor'),
    ('Mexican 80s', 2, 'bronco', 'Salvaje y Tierno', 'Libros Tontos'),
    ('Mexican 80s', 3, 'jose-jose', 'Gracias', 'Preso'),
    ('Mexican 80s', 4, 'luis-miguel', 'Soy Como Quiero Ser', 'Ahora Te Puedes Marchar'),
    ('Mexican 80s', 5, 'jose-jose', 'Mi Vida', 'Desesperado'),
    ('Mexican 80s', 6, 'los-lobos', 'La Bamba / Charlena', 'La Bamba'),
    ('Mexican 80s', 7, 'jose-jose', 'Secretos', 'Lo dudo'),
    ('Mexican 80s', 8, 'bronco', 'Salvaje y Tierno', 'Con Zapatos de Tacón'),
    ('Mexican 80s', 9, 'jose-jose', 'Reflexiones', 'Payaso'),
    ('Mexican 80s', 10, 'luis-miguel', 'Busca Una Mujer', 'La Incondicional'),
    ('Mexican 80s', 11, 'jose-jose', 'Secretos', 'Lágrimas'),
    ('Mexican 80s', 12, 'bronco', 'Salvaje y Tierno', 'Oro'),
    ('Mexican 80s', 13, 'jose-jose', 'Promesas', 'Amantes'),

    ('Rock en tu idioma', 1, 'soda-stereo', 'Soda Stereo', 'Por Qué No Puedo Ser Del Jet Set?'),
    ('Rock en tu idioma', 2, 'caifanes', 'El Nervio Del Volcan', 'Afuera'),
    ('Rock en tu idioma', 3, 'heroes-del-silencio', 'Senderos De Traición', 'Entre dos tierras'),
    ('Rock en tu idioma', 4, 'hombres-g', 'La Cagaste... Burt Lancaster', 'Te quiero'),
    ('Rock en tu idioma', 5, 'maldita-vecindad', 'El Circo', 'Pachuco'),
    ('Rock en tu idioma', 6, 'soda-stereo', 'Nada Personal', 'Cuando Pase El Temblor'),
    ('Rock en tu idioma', 7, 'radio-futura', 'La Ley Del Desierto', 'Escuela de Calor'),
    ('Rock en tu idioma', 8, 'cafe-tacvba', 'Re', 'La ingrata'),
    ('Rock en tu idioma', 9, 'molotov', 'Dance And Dense Denso', 'Frijolero'),
    ('Rock en tu idioma', 10, 'gustavo-cerati', 'Bocanada', 'Puente'),
    ('Rock en tu idioma', 11, 'zoe', 'Rocanlover', 'Veneno'),
    ('Rock en tu idioma', 12, 'soda-stereo', 'Canción Animal', 'De Música Ligera'),
    ('Rock en tu idioma', 13, 'gustavo-cerati', 'Ahí Vamos', 'Crimen'),
    ('Rock en tu idioma', 14, 'cafe-tacvba', 'Cuatro Caminos', 'Eres'),

    ('Coding Focus', 1, 'daft-punk', 'TRON: Legacy', 'The Grid'),
    ('Coding Focus', 2, 'deadmau5', 'stuff i used to do', 'Long Walk off a Short Pier'),
    ('Coding Focus', 3, 'pink-floyd', 'The Endless River', 'It''s What We Do'),
    ('Coding Focus', 4, 'disclosure', 'Settle (Special Edition)', 'Apollo'),
    ('Coding Focus', 5, 'nicolas-jaar', 'Time For Us', 'Mi Mujer'),
    ('Coding Focus', 6, 'daft-punk', 'TRON: Legacy', 'Solar Sailer'),
    ('Coding Focus', 7, 'deadmau5', '4x4=12', 'Some Chords'),
    ('Coding Focus', 8, 'flume', 'Hyperreal', 'Hyperreal'),
    ('Coding Focus', 9, 'daft-punk', 'Homework', 'Revolution 909'),
    ('Coding Focus', 10, 'pink-floyd', 'The Endless River', 'Louder than Words'),
    ('Coding Focus', 11, 'deadmau5', 'Random Album Title', 'Brazil (2nd Edit)'),
    ('Coding Focus', 12, 'daft-punk', 'Random Access Memories', 'Contact'),
    ('Coding Focus', 13, 'daft-punk', 'TRON: Legacy', 'End of Line'),

    ('Tokyo Commute', 1, 'junko-yagami', '黄昏のBAY CITY', '黄昏のBAY CITY'),
    ('Tokyo Commute', 2, 'daft-punk', 'Discovery', 'One More Time'),
    ('Tokyo Commute', 3, 'superorganism', 'Superorganism', 'Everybody Wants To Be Famous'),
    ('Tokyo Commute', 4, 'jamiroquai', 'Travelling Without Moving (Remastered)', 'Cosmic Girl'),
    ('Tokyo Commute', 5, 'gorillaz', 'Gorillaz', '19-2000'),
    ('Tokyo Commute', 6, 'kungs', 'Disco Night', 'Disco Night'),
    ('Tokyo Commute', 7, 'daft-punk', 'Discovery', 'Something About Us'),
    ('Tokyo Commute', 8, 'earth-wind-fire', 'Raise!', 'Let''s Groove'),
    ('Tokyo Commute', 9, 'calvin-harris', 'Motion', 'Summer'),
    ('Tokyo Commute', 10, 'franz-ferdinand', 'Franz Ferdinand', 'Take Me Out'),
    ('Tokyo Commute', 11, 'the-b-52-s', 'Cosmic Thing', 'Love Shack'),
    ('Tokyo Commute', 12, 'daft-punk', 'Discovery', 'Voyager'),

    ('Indie Night', 1, 'the-strokes', 'Is This It', 'Last Nite'),
    ('Indie Night', 2, 'arctic-monkeys', 'Favourite Worst Nightmare', 'Fluorescent Adolescent'),
    ('Indie Night', 3, 'franz-ferdinand', 'Franz Ferdinand', 'The Dark Of The Matinée'),
    ('Indie Night', 4, 'the-killers', 'Hot Fuss', 'Somebody Told Me'),
    ('Indie Night', 5, 'radiohead', 'OK Computer', 'Paranoid Android'),
    ('Indie Night', 6, 'the-strokes', 'Room On Fire', 'Reptilia'),
    ('Indie Night', 7, 'arctic-monkeys', 'AM', 'R U Mine?'),
    ('Indie Night', 8, 'muse', 'Origin of Symmetry', 'Plug in Baby'),
    ('Indie Night', 9, 'orange-juice', 'Rip It Up', 'I Can''t Help Myself'),
    ('Indie Night', 10, 'franz-ferdinand', 'You Could Have It So Much Better', 'Do You Want To'),
    ('Indie Night', 11, 'the-killers', 'Hot Fuss', 'All These Things That I''ve Done'),
    ('Indie Night', 12, 'coldplay', 'A Rush of Blood to the Head', 'Clocks'),
    ('Indie Night', 13, 'the-strokes', 'Is This It', 'Someday'),
    ('Indie Night', 14, 'arctic-monkeys', 'Whatever People Say I Am, That''s What I''m Not', 'When The Sun Goes Down'),
    ('Indie Night', 15, 'radiohead', 'OK Computer', 'Karma Police'),

    ('Festival Mainstage', 1, 'swedish-house-mafia', 'Until Now', 'Don''t You Worry Child'),
    ('Festival Mainstage', 2, 'calvin-harris', '18 Months', 'Sweet Nothing (feat. Florence Welch)'),
    ('Festival Mainstage', 3, 'daft-punk', 'Musique, Vol. 1', 'Harder, Better, Faster, Stronger'),
    ('Festival Mainstage', 4, 'kygo', 'Cloud Nine', 'Firestone'),
    ('Festival Mainstage', 5, 'disclosure', 'Settle (Special Edition)', 'When A Fire Starts To Burn'),
    ('Festival Mainstage', 6, 'alok', 'Never Let Me Go', 'Never Let Me Go'),
    ('Festival Mainstage', 7, 'deadmau5', '5 years of mau5', 'Aural Psynapse'),
    ('Festival Mainstage', 8, 'sofi-tukker', 'Drinkee', 'Drinkee'),
    ('Festival Mainstage', 9, 'calvin-harris', 'One Kiss', 'One Kiss'),
    ('Festival Mainstage', 10, 'zedd', 'True Colors', 'Papercut'),
    ('Festival Mainstage', 11, 'kungs', 'More Mess', 'More Mess'),
    ('Festival Mainstage', 12, 'daft-punk', 'Human After All', 'Robot Rock'),
    ('Festival Mainstage', 13, 'disclosure', 'Settle (Special Edition)', 'You & Me (Flume Remix)'),
    ('Festival Mainstage', 14, 'lp-giobbi', 'Meet Again', 'Meet Again'),

    ('Sunday Morning', 1, 'the-beatles', 'Abbey Road', 'Here Comes the Sun'),
    ('Sunday Morning', 2, 'elliott-smith', 'Either/Or', 'Between The Bars'),
    ('Sunday Morning', 3, 'natalia-lafourcade', 'Hasta la Raíz (Edición Especial)', 'Mi Lugar Favorito'),
    ('Sunday Morning', 4, 'dave-brubeck', 'Dave Brubeck''s Greatest Hits', 'Take Five'),
    ('Sunday Morning', 5, 'radiohead', 'OK Computer', 'No Surprises'),
    ('Sunday Morning', 6, 'amy-winehouse', 'Lioness: Hidden Treasures', 'The Girl From Ipanema'),
    ('Sunday Morning', 7, 'coldplay', 'Parachutes', 'Trouble'),
    ('Sunday Morning', 8, 'bee-gees', 'Timeless - The All-Time Greatest Hits', 'How Deep Is Your Love'),
    ('Sunday Morning', 9, 'pink-floyd', 'Atom Heart Mother', 'Fat Old Sun'),
    ('Sunday Morning', 10, 'the-beatles', 'Rubber Soul', 'In My Life'),
    ('Sunday Morning', 11, 'george-harrison', 'Cloud Nine', 'Got My Mind Set on You'),
    ('Sunday Morning', 12, 'lyle-ritz', 'A Night of Ukulele Jazz/Live At McCabe''s', 'Bluesette');

UPDATE community_entry e
SET track_id = (SELECT min(t.track_id)
                FROM artist ar
                JOIN album al ON al.artist_id = ar.artist_id
                JOIN track t  ON t.album_id = al.album_id
                WHERE ar.slug = e.artist AND al.title = e.album AND t.name = e.track);

DO $$
DECLARE missing TEXT;
BEGIN
    SELECT string_agg(format('%s #%s (%s / %s / %s)', playlist, ord, artist, album, track), E'\n')
    INTO missing FROM community_entry WHERE track_id IS NULL;
    IF missing IS NOT NULL THEN
        RAISE EXCEPTION E'DB-11: songs not in the catalog:\n%', missing;
    END IF;
END $$;

-- Songs go only into the playlists this run created
INSERT INTO playlist_track (playlist_id, track_id)
SELECT n.playlist_id, e.track_id
FROM community_entry e
JOIN community_new n ON n.name = e.playlist
ORDER BY n.playlist_id, e.ord;

-- Favorites: each new playlist has at least one, so all 13 are public (DB-03),
-- and six of oscargm's become public too. Each listener has 5.
-- No ON CONFLICT: the limit trigger runs before it.
CREATE TEMP TABLE community_favorite (username, owner, playlist) ON COMMIT DROP AS
VALUES
    ('peter.parker',  'peter.parker',  'Space Rock'),
    ('peter.parker',  'peter.parker',  'Night Drive'),
    ('peter.parker',  'peter.parker',  'Fab Four Deep Cuts'),
    ('peter.parker',  'ned.leeds',     'Coding Focus'),
    ('peter.parker',  'oscargm',       'Hijo de su pin floi'),
    ('mj.watson',     'mj.watson',     'Road Trip'),
    ('mj.watson',     'mj.watson',     'Sobremesa'),
    ('mj.watson',     'miles.morales', 'Boleros'),
    ('mj.watson',     'peter.parker',  'Night Drive'),
    ('mj.watson',     'oscargm',       'Beatles'),
    ('miles.morales', 'miles.morales', 'Boleros'),
    ('miles.morales', 'miles.morales', 'Mexican 80s'),
    ('miles.morales', 'miles.morales', 'Rock en tu idioma'),
    ('miles.morales', 'mj.watson',     'Road Trip'),
    ('miles.morales', 'oscargm',       'Cerati'),
    ('ned.leeds',     'ned.leeds',     'Coding Focus'),
    ('ned.leeds',     'ned.leeds',     'Tokyo Commute'),
    ('ned.leeds',     'gwen.stacy',    'Festival Mainstage'),
    ('ned.leeds',     'oscargm',       'Disclosure'),
    ('ned.leeds',     'oscargm',       'Punchis Punchis'),
    ('gwen.stacy',    'gwen.stacy',    'Indie Night'),
    ('gwen.stacy',    'gwen.stacy',    'Festival Mainstage'),
    ('gwen.stacy',    'gwen.stacy',    'Sunday Morning'),
    ('gwen.stacy',    'ned.leeds',     'Tokyo Commute'),
    ('gwen.stacy',    'oscargm',       'Música y comfort para volar');

INSERT INTO playlist_follow (user_id, playlist_id)
SELECT fan.user_id, p.playlist_id
FROM community_favorite f
JOIN app_user fan   ON fan.username = f.username
JOIN app_user owner ON owner.username = f.owner
JOIN playlist p     ON p.owner_id = owner.user_id AND p.name = f.playlist
WHERE NOT EXISTS (SELECT 1 FROM playlist_follow x WHERE x.user_id = fan.user_id AND x.playlist_id = p.playlist_id);

-- Start the new playlists at version 1, like the rest of the seed
UPDATE playlist SET version = 1 WHERE playlist_id IN (SELECT playlist_id FROM community_new) AND version <> 1;

COMMIT;
```

**Where it went:**

- **db-postgresql-runlist:** section 6 of `db/init/02_data.sql` (the same block without its own `BEGIN`/`COMMIT`, after the track limit is turned back on), `verify.sql` (`app_user` 6, `auth.user_account` 6, `playlist` 33, `playlist_follow` 25, `playlist_track` 2492), `docs/data-model.md` (*About the data*), example 28's comment, the README and its CLAUDE.md.
- **Dev** (2026-12-02): the script above on the running `music-db-postgres`, after a `pg_dump`, without a reset. Dev already had 5 favorites of `oscargm`'s own, so it shows 23 public playlists and 30 favorites.
- **Prod** (2026-12-02): after the VM's `backup` (`music_db-20261202T112412Z.dump`), the script above through `gcloud compute ssh runlist-db --tunnel-through-iap --command 'sudo docker exec -i runlist-postgres psql -U music -d music_db -v ON_ERROR_STOP=1' < db11_community.sql`. Prod then had exactly the new seed's counts: 6 users, 33 playlists, 2492 entries, 25 favorites; `random_playlists(<oscargm>, 50)` returns 13.
- **API and UI:** no change. `random_playlists` and the profile endpoints read the new rows as they are.

**Checked** on throwaway databases: one loaded from the new `db/init`, one from the previous seed with the script applied on top. Both end identical (same users, playlists, entries in order, favorites); verify and every example run clean; a second run changes nothing; with a username taken by another email the script stops at the guard; the undo below brings the counts back to the previous seed exactly.

**Verify** after applying:

```sql
SELECT u.username, p.name, p.visibility, p.follower_count,
       (SELECT count(*) FROM playlist_track t WHERE t.playlist_id = p.playlist_id) AS songs
FROM playlist p JOIN app_user u ON u.user_id = p.owner_id
WHERE p.visibility = 'public'
ORDER BY u.username, p.name;               -- expect: 19 rows (13 community, 6 of oscargm's)
```

**Undo:** `DELETE FROM app_user WHERE username IN ('peter.parker','mj.watson','miles.morales','ned.leeds','gwen.stacy') AND email LIKE '%@example.com';` The cascades remove their accounts, playlists, songs and favorites. DB-03 then makes `oscargm`'s six playlists private again, unless someone else has them as a favorite. **A real person who favorited one of the community playlists loses that favorite.**

---

## Error mapping

The API translates these database errors by SQLSTATE and constraint name. These rows extend [Mapping database errors to HTTP](API-Design.md#mapping-database-errors-to-http).

| Raised by | SQLSTATE | Constraint name | HTTP | Error code |
|---|---|---|---|---|
| DB-01 | `23514` check_violation | `playlist_follow_limit` | 422 | `favorite_limit_reached` |
| DB-03 | `23514` check_violation | `playlist_visibility_derived` | 422 | `visibility_follows_favorites` |
| DB-04 | `23514` check_violation | `playlist_track_limit` | 422 | `playlist_full` |
| DB-05 | `23514` check_violation | `playlist_owner_limit` | 422 | `playlist_limit_reached` |
| DB-03 (with `REPEATABLE READ` or `SERIALIZABLE`) | `40001` serialization_failure | – | retry once, then 409 | `conflict` |

`RAISE … USING CONSTRAINT = '…'` fills in the error's constraint field, the same field that real constraints fill in, so the API's existing "map by constraint name" code handles these too.

---

## Migration order and rollback

Run in this order. Each step is safe to run alone.

| Step | Change | Notes |
|---|---|---|
| 1 | DB-00 | Extensions and `immutable_unaccent`. |
| 2 | DB-02 | Check only. Fix any self-check before going on. |
| 3 | Data checks for DB-01, DB-04, DB-05 | The three "more than the limit" queries must return nothing, except the seed playlists DB-04 describes. |
| 4 | DB-01, DB-04, DB-05 | The three limit triggers. Independent of each other. |
| 5 | DB-03 part 1 and 4 | New default, then migrate the data. |
| 6 | DB-03 part 2 and 3 | The sync trigger, then the guard. The guard must come **after** the data migration. |
| 7 | DB-06, DB-07 | Functions and index. |
| 8 | DB-08 | View, indexes, function. The first build reads all of `track_detail`. |
| 9 | DB-09 | Indexes. Use `CREATE INDEX CONCURRENTLY` on a live database (outside a transaction). |

**Rollback:** reverse order, using each section's **Undo**. The only change that can't be undone automatically is DB-03's data migration; save `(playlist_id, visibility)` before step 5.

**The API must ship with or after these changes.** The API's new checks (refusing `visibility`, the follow-response body) work without them, but the limits and the visibility rule only hold once the triggers exist.

---

## Verification script

Run inside a transaction that's rolled back at the end, so it leaves nothing behind (in dev: `make psql` in db-postgresql-runlist). It creates its own users and playlists, so it doesn't depend on the seed. Each check shows the result to expect.

```sql
BEGIN;

-- Helpers: three throwaway users
INSERT INTO app_user (username, display_name, email)
VALUES ('verify_a', 'Verify A', 'verify_a@example.com'),
       ('verify_b', 'Verify B', 'verify_b@example.com'),
       ('verify_c', 'Verify C', 'verify_c@example.com');
CREATE TEMP TABLE u AS SELECT username, user_id FROM app_user
  WHERE username IN ('verify_a','verify_b','verify_c');

-- DB-03: a new playlist is private, whatever the client sends
INSERT INTO playlist (name, owner_id, visibility)
VALUES ('Verify DB', (SELECT user_id FROM u WHERE username='verify_a'), 'public')
RETURNING playlist_id, visibility;                                   -- expect: private

-- DB-03: the owner favorites it → public
INSERT INTO playlist_follow (user_id, playlist_id)
SELECT user_id, (SELECT playlist_id FROM playlist WHERE name='Verify DB') FROM u WHERE username='verify_a';
SELECT visibility FROM playlist WHERE name='Verify DB';              -- expect: public

-- D-10: verify_b favorites it, the owner unfavorites → still public
INSERT INTO playlist_follow (user_id, playlist_id)
SELECT user_id, (SELECT playlist_id FROM playlist WHERE name='Verify DB') FROM u WHERE username='verify_b';
DELETE FROM playlist_follow WHERE playlist_id = (SELECT playlist_id FROM playlist WHERE name='Verify DB')
  AND user_id = (SELECT user_id FROM u WHERE username='verify_a');
SELECT visibility FROM playlist WHERE name='Verify DB';              -- expect: public

-- BR-13: the last favorite goes → private
DELETE FROM playlist_follow WHERE playlist_id = (SELECT playlist_id FROM playlist WHERE name='Verify DB');
SELECT visibility FROM playlist WHERE name='Verify DB';              -- expect: private

-- DB-03 guard: a direct change is refused
SAVEPOINT s;
UPDATE playlist SET visibility = 'public' WHERE name='Verify DB';    -- expect: ERROR, playlist_visibility_derived
ROLLBACK TO SAVEPOINT s;

-- DB-04: the 21st track is refused
SAVEPOINT s;
INSERT INTO playlist_track (playlist_id, track_id)
SELECT (SELECT playlist_id FROM playlist WHERE name='Verify DB'), track_id
FROM track ORDER BY track_id LIMIT 21;                               -- expect: ERROR, playlist_track_limit
ROLLBACK TO SAVEPOINT s;

-- DB-01: a sixth favorite is refused (own playlists count, DB-02)
INSERT INTO playlist (name, owner_id)
SELECT 'Verify fav ' || n, (SELECT user_id FROM u WHERE username='verify_c') FROM generate_series(1, 6) n;
INSERT INTO playlist_follow (user_id, playlist_id)
SELECT owner_id, playlist_id FROM playlist WHERE name IN ('Verify fav 1','Verify fav 2','Verify fav 3','Verify fav 4','Verify fav 5');
SAVEPOINT s;
INSERT INTO playlist_follow (user_id, playlist_id)
SELECT owner_id, playlist_id FROM playlist WHERE name = 'Verify fav 6';   -- expect: ERROR, playlist_follow_limit
ROLLBACK TO SAVEPOINT s;

-- DB-05: a 21st owned playlist is refused (verify_c owns 6)
SAVEPOINT s;
INSERT INTO playlist (name, owner_id)
SELECT 'Verify own ' || n, (SELECT user_id FROM u WHERE username='verify_c')
FROM generate_series(1, 15) n;                                       -- expect: ERROR, playlist_owner_limit
ROLLBACK TO SAVEPOINT s;

-- DB-06 / DB-07 / DB-08: functions answer
SELECT count(*) FROM random_tracks(20);                              -- expect: 20 (or close, with gaps)
SELECT count(*) FROM random_playlists((SELECT user_id FROM u WHERE username='verify_b'), 12);
                                                                     -- expect: up to 12, all public, none owned by verify_b
SELECT * FROM search_tracks('jose', 5);                              -- expect: José José tracks
SELECT DISTINCT total FROM search_tracks('daft punk', 20);           -- expect: the number of Daft Punk tracks

-- Invariant: every playlist's visibility matches its favorites
SELECT playlist_id, visibility FROM playlist p
WHERE visibility <> CASE WHEN EXISTS (SELECT 1 FROM playlist_follow f WHERE f.playlist_id = p.playlist_id)
                         THEN 'public' ELSE 'private' END;           -- expect: no rows

ROLLBACK;
```

The last query is also a good permanent check for the database project's `make verify`.

---

## Open items

| ID | Item |
|---|---|
| DBO-01 | **Done** (when DB-00 to DB-10 moved into db-postgresql-runlist): verify every row in [Assumptions](#assumptions-about-the-current-schema), especially DB-02 and the `track_detail` column names. |
| DBO-02 | **Done:** folded into `db/init/01_schema.sql` (the database project has no migrations; a reset reloads it). |
| DBO-03 | **Done:** the seed inserts playlists without a visibility. It has no follows, so all 20 seed playlists are private until someone favorites one. |
| DBO-04 | **Done** for `docs/data-model.md`. Check that the schema diagram (`docs/music-db-schema.jpg`) shows the `auth` schema and `track_search`. |
| DBO-05 | `unlisted` and `share_token` stay unused until share links for private playlists exist (UI-Design.md, Future extensions). Keep the lookup value, or drop it then. |
| DBO-07 | Seed playlists with more than 20 tracks (DB-04): all 20 of them, kept and closed to new tracks. If the seed should obey the limit, trim each one to its first 20 entries and remove the exception from `make verify`. |
| DBO-06 | Duplicate tracks in a playlist (UI-Design.md Q-05): if they're forbidden, add `UNIQUE (playlist_id, track_id)` to `playlist_track`, after removing existing duplicates. |
| DBO-08 | **Decided 2026-12-02: yes.** DB-11's listeners favorite six of `oscargm`'s playlists, which makes them public. It also answers API-Test-Design.md Q-T-06: those six are public sources over 20 tracks. |
| DBO-09 | **Decided 2026-12-02: no label.** DB-11's listeners don't say they're samples; they're named after Spider-Man characters instead of the design's example people. |
