# Mixtape — Bug Hunt Submission

## AI usage

I used Claude throughout this project, mostly for orientation and verification rather than for guessing at fixes blind. Specifics:

- **Initial environment issues.** Before I even got to the code, I hit a couple of setup problems — an `ImportError` on `flask run` and a `403`/blank page hitting `localhost:5000`. AI walked me through both: the import error turned out to be a stale `PATH` picking up a different project's venv, and the blank page was macOS's AirPlay Receiver squatting on port 5000 (classic `localhost` vs `127.0.0.1` gotcha on Mac). Neither was a bug in this app — good to rule out early instead of chasing them into the code.
- **Codebase orientation.** I had it read every route file, every service file, `models.py`, and the existing tests, and asked it to summarize what each module is responsible for and to trace the add-song-to-playlist → notification flow end to end. That's the basis for the codebase map below. I read the actual files myself afterward to confirm the summary matched what was on the page — a couple of the "patterns noticed" bullets (the `users.get_user` route bypassing the service layer, the `to_dict()` convention) are things I verified by finding the exact lines myself, not just taking the summary on faith.
- **Where it was flat-out wrong.** For issues #2 and #3, AI proposed specific root causes from reading the code (a SQL join fanning out rows in search, a naive/aware datetime mismatch in the feed filter) and I had it actually try to reproduce both against a real database — in-memory and, for the feed one, a fresh Python process reading from a file-based SQLite DB (to rule out session caching hiding the real behavior). Both hypotheses failed to reproduce. I did not fix or write up either of those two — I only used the ones that actually reproduced. This is the main reason I'm confident in the three RCA entries below: each one is backed by an actual failing test or a hand-rolled reproduction script I ran myself, not just "this looks wrong."
- **Debugging/fix verification.** For each of the three bugs I fixed, I had AI trace the exact function, and I separately ran the existing test suite plus manual reproduction scripts before and after each change to confirm the fix actually closed the gap without breaking adjacent behavior (e.g., checking a single-song playlist, checking that self-ratings don't spam a notification to yourself).
- Where I didn't just take its word for something, I've noted it explicitly in the entries below.

## Codebase map

### Main files and what they do

- **`app.py`** — Flask application factory (`create_app`). Configures the SQLAlchemy DB URI (defaults to local sqlite, overridable via `DATABASE_URL` env var), initializes the `db` extension, registers the four blueprints under their URL prefixes (`/songs`, `/playlists`, `/users`, `/feed`), and calls `db.create_all()` at startup. `db` is defined here (not in `models.py`) so both `models.py` and every service can import it without a circular import.

- **`models.py`** — All 7 SQLAlchemy models plus 3 association tables:
  - `User`, `Tag`, `Song`, `ListeningEvent`, `Rating`, `Playlist`, `Notification`.
  - `friendships` — self-referential many-to-many on `User` (symmetric; seeding inserts both directions explicitly).
  - `song_tags` — plain many-to-many between `Song` and `Tag`.
  - `playlist_entries` — many-to-many between `Playlist` and `Song`, but **not a plain join table** — it carries extra columns (`position`, `added_by`, `added_at`). This is what lets a playlist have an explicit song order and track who added each song, instead of relying on insertion order.
  - Every model has a `to_dict()` method — this is the sole serialization path; routes never build response dicts by hand.
  - Ratings are their own table (`Rating`), not a column on `Song` — a `UniqueConstraint(user_id, song_id)` enforces one rating per user per song (re-rating updates in place, see below).

- **`routes/`** — one blueprint per resource, each a thin HTTP adapter:
  - `songs.py` — search, get-by-id, rate, log-a-listen.
  - `playlists.py` — create, get-by-id, list songs, add a song.
  - `users.py` — get profile, get streak, get/mark notifications.
  - `feed.py` — friends-listening-now, activity feed.
  - Every route: pulls params from `request`, calls exactly one service function, wraps it in `try/except ValueError` to turn domain errors into a 404/400 JSON response. No route touches `db` directly except `users.get_user`, which does a raw `db.session.get(User, ...)` lookup instead of going through a service — the one inconsistency in an otherwise strict "routes call services" rule.

- **`services/`** — all business logic:
  - `streak_service.py` — `record_listening_event` (creates a `ListeningEvent`, then updates the streak) and `update_listening_streak` (day-diff logic: same day → no-op, +1 day → increment, gap → reset to 1).
  - `feed_service.py` — `get_friends_listening_now` (last-24h events per friend, deduped to one per friend) and `get_activity_feed` (last N events, no recency filter).
  - `search_service.py` — `search_songs` (title/artist `ILIKE` match) and `get_song`.
  - `notification_service.py` — `create_notification` (generic writer), `add_to_playlist` (adds song + notifies original sharer), `rate_song`, `get_notifications`, `mark_as_read`.
  - `playlist_service.py` — `create_playlist`, `get_playlist`, `get_playlist_songs` (ordered by `position`), `get_user_playlists`.
  - Every public function either returns a model instance / dict or raises `ValueError` with a message — that's the only error-signaling convention in the codebase, and it's what routes rely on to pick a status code.

- **`seed_data.py`** — wipes and repopulates the DB with 5 users (with a friendship graph), 25 songs (grouped deliberately by 0/1/3+ tags), 3 playlists, and a mix of recent/older `ListeningEvent`s.

- **`tests/`** — `test_streaks.py`, `test_search.py`, `test_playlists.py`. Each hits the service function directly (no HTTP layer), using an in-memory sqlite DB per test via a `pytest.fixture`. There's no `test_feed.py` or `test_notifications.py` — those two services had no coverage going in, which lines up with issues #2 and #4.

### Data flow — adding a song to a playlist (triggers a notification)

1. `POST /playlists/<playlist_id>/songs` with `{song_id, added_by}` hits `add_song()` in [routes/playlists.py:43](routes/playlists.py#L43).
2. The route does only input validation (`song_id`/`added_by` present) and delegates to `add_to_playlist(playlist_id, song_id, added_by)` in [services/notification_service.py:35](services/notification_service.py#L35).
3. That service function:
   - Loads `Song`, `User` (adder), and `Playlist`, raising `ValueError` (→ 400 in the route) if any is missing.
   - Appends the song to `playlist.songs` (the ORM `secondary=playlist_entries` relationship) **only if it isn't already there**, then commits.
   - If the adder is *not* the song's original sharer (`song.shared_by != added_by_user_id`), calls `create_notification(...)` to write a `Notification` row for `song.shared_by` with type `"song_added_to_playlist"`.
4. The route returns `{"message": "Song added to playlist"}`, 201. The notification itself is only visible later, via `GET /users/<user_id>/notifications`.

This is also exactly the flow that exposes issue #4: `rate_song()` in the same file follows the identical shape — load song, load user, write a row — but (before my fix) never called `create_notification`. See the RCA entry below.

### Patterns noticed

- **Routes are dumb, services own all logic.** Every route is: parse input → call one service function → serialize. The one exception is `users.get_user`, which queries `db` directly instead of via a service.
- **`ValueError` is the only error channel.** Services never return `None`/error codes; they raise `ValueError`, and routes map that to 400 (bad input) or 404 (not found) depending on the route.
- **`to_dict()` on every model is the only serialization boundary.** No schema library, no manual dict-building in routes.
- **String UUIDs everywhere**, generated in Python (`generate_uuid()`) rather than DB-native UUID/autoincrement.
- **Association tables aren't always "just" join tables.** `friendships` and `song_tags` are pure many-to-many, but `playlist_entries` smuggles in ordering (`position`) and provenance (`added_by`, `added_at`) — exactly the kind of table where a naive query (slicing, joining without care) silently breaks a feature. This turned out to be directly relevant to issue #5.
- **Timestamps are `datetime.now(timezone.utc)`** at the Python level via column `default=lambda: ...`, but SQLite has no native timezone-aware storage — `streak_service.py` explicitly re-attaches `tzinfo=timezone.utc` if it's missing when comparing `last_listened_at`, which is a defensive check other time-based services don't have.

## Root cause analysis

### Issue #1 — My listening streak keeps resetting

**How I reproduced it:** Ran the existing (failing) test `tests/test_streaks.py::test_streak_increments_on_sunday` — it sets a user's last listen to a Saturday, calls `update_listening_streak` again with a Sunday timestamp, and expects the streak to go from 1 to 2. Before my fix it asserted `1 == 2` and failed. I also reproduced it by hand against a simulated version of kenji's real account: set `listening_streak = 12` and `last_listened_at` to a Saturday, then called `update_listening_streak` with a Sunday datetime one day later. Streak came back as `1`, matching kenji's report exactly (expected 13, got 1).

**How I found the root cause:** Started at `GET /users/<id>/streak` in `routes/users.py`, which just calls `get_streak()` — that function only reads `user.listening_streak`, so the bug had to be in whatever writes that field. That's `update_listening_streak()` in `services/streak_service.py`. Reading it line by line, the day-diff branch is: 0 days → no-op, 1 day → increment, anything else → reset to 1. The increment branch had an extra condition tacked onto it: `elif days_since_last == 1 and today.weekday() != 6:`. That second clause doesn't belong in a "how many days passed" calculation at all, which is what made me confident this was the actual cause and not just a suspicious area — everywhere else in the function, the day-of-week is irrelevant.

**The root cause:** Python's `datetime.weekday()` returns `6` for Sunday. The increment branch required `days_since_last == 1` **and** `today.weekday() != 6`. So whenever "today" (the day of the new listen) was a Sunday, the second condition was `False`, the `elif` didn't match, and execution fell through to the `else` branch, which unconditionally resets the streak to `1` — even though only one day had passed and the streak should have incremented. Since this only triggers when the *new* listen lands on a Sunday, it silently discards a full week's streak once a week, exactly as kenji described.

**My fix and side-effect check:** Removed the `and today.weekday() != 6` clause entirely in [services/streak_service.py:73](services/streak_service.py#L73), so the branch is just `elif days_since_last == 1:`. I checked for any other weekday-dependent logic elsewhere in the codebase (`grep -rn "weekday\|isoweekday"`) and found none outside this one function and its test file, so there was no other logic relying on that condition. Ran the full `tests/test_streaks.py` suite afterward — all 5 tests pass, including the same-day no-op case and the skipped-day reset case, so the fix doesn't affect any of the other boundary conditions, only the one that was wrong.

---

### Issue #5 — The last song in a playlist never shows up

**How I reproduced it:** Ran the existing (failing) tests in `tests/test_playlists.py` — `test_playlist_returns_all_songs` seeds a playlist with 5 songs and asserts `get_playlist_songs` returns all 5; before my fix it returned 4. I also wrote a smaller reproduction for the sharpest version of this: a playlist with exactly **one** song. Before the fix, `get_playlist_songs` returned an empty list for it — a playlist that clearly has a song showing zero.

**How I found the root cause:** `GET /playlists/<id>/songs` in `routes/playlists.py` calls `get_playlist_songs()` in `services/playlist_service.py`, which is a short function: query all songs joined through `playlist_entries`, ordered by `position`, then return them. The query itself looked correct — it orders ascending by position, which is the right column for playlist order. The return line, though, was `[song.to_dict() for song in songs[:-1]]` instead of `[song.to_dict() for song in songs]`. Since the query result is already ordered ascending by position, the last element of that list is always the song with the highest position — i.e., whichever one was added most recently. That's the exact behavior darius described: "the missing one is always whatever was added most recently," and adding a new song shifts which song gets cut off.

**The root cause:** An off-by-one slice. `songs[:-1]` drops the last item of any non-empty list, regardless of how many songs are in it. Because `songs` is already sorted ascending by `position`, the dropped item is always the most-recently-added song. This isn't a query bug — the SQL is fetching and ordering the right rows — it's a Python slicing mistake applied after the correct data was already retrieved.

**My fix and side-effect check:** Changed the return line in [services/playlist_service.py:66](services/playlist_service.py#L66) to return `songs` directly, no slice. Checked the boundary conditions on both sides: an empty playlist still correctly returns `[]` (slicing `[]` and not slicing `[]` both give `[]`, so that case was already passing and stays passing), and a single-song playlist now correctly returns that one song instead of an empty list (I confirmed this by hand since there wasn't an existing test for exactly one song). Ran the full `tests/test_playlists.py` suite — all 3 pass, including the ordering test, so songs still come back in the right order, just no longer truncated.

---

### Issue #4 — I got notified when a friend added my song to a playlist but not when they rated it

**How I reproduced it:** Wrote a small script that mirrors aaliya's steps: create two users, have one share a song, have the other rate it via `rate_song()`, then check `get_notifications()` for the sharer. Before my fix, the rating saved successfully (visible via `song.to_dict()`/`Rating.to_dict()`) but the sharer's notification list stayed empty — matching aaliya's report exactly ("rating is saved... but no notification is ever created").

**How I found the root cause:** Since `add_to_playlist` (which works correctly) and `rate_song` (which doesn't) both live in `services/notification_service.py`, I read them side by side instead of guessing. `add_to_playlist` does: load the relevant records → perform the write → commit → check `if song.shared_by != added_by_user_id` → call `create_notification(...)`. `rate_song` does: load the relevant records → perform the write (create or update the `Rating`) → commit → **return**. There's no equivalent notification check or call anywhere in the function. This isn't a typo or a broken condition like the other two bugs — the notification-sending step is architecturally missing from this function entirely, even though the surrounding function has the exact same shape as its working counterpart.

**The root cause:** `rate_song()` never calls `create_notification()`. Every other piece of the pattern is there (look up the song, look up the acting user, perform the write, commit), but the step that would notify `song.shared_by` was simply never added to this function, unlike `add_to_playlist`, which has that step. It's a missing feature within an established pattern, not a logic error in existing code.

**My fix and side-effect check:** Added a block to [services/notification_service.py](services/notification_service.py) after the rating is committed, mirroring `add_to_playlist`'s pattern exactly: `if song.shared_by != user_id: create_notification(user_id=song.shared_by, notification_type="song_rated", body=f"{rater.username} rated your song '{song.title}' {score} stars.")`. I checked two side cases by hand: rating your own shared song does **not** notify yourself (same self-check as the playlist-add path), and re-rating the same song by the same person notifies again each time — which is consistent with `add_to_playlist`'s existing behavior (it also doesn't dedupe repeat notifications), so this isn't a new inconsistency I introduced. Ran the full test suite (`pytest tests/`, all 13 tests) afterward — no existing test touches notifications, so nothing there could have regressed, and none of the streak/search/playlist tests were affected by this change since it's isolated to `rate_song`.

## Bugs investigated but not fixed

I read all five issues before choosing, and looked into issues #2 and #3 as well. For both, my initial hypothesis (formed from reading the code) did not survive an actual reproduction attempt, so I chose not to write up or "fix" a root cause I hadn't verified:

- **#3 (search duplicates):** Hypothesized that the `outerjoin(song_tags, ...)` in `search_songs` fans out one result row per tag, since it joins to a tags table without filtering or deduping on tags. Tested directly against a 3-tag song (matching the existing `test_search_no_duplicates_multi_tag_song` test, which currently passes) and separately against the full seeded dataset. Raw SQL does return 3 fanned-out rows, but SQLAlchemy 2.0's legacy `Query.all()` deduplicates ORM entities by primary key before handing them back, so the caller never actually sees duplicates in this environment. The join is unnecessary dead code, but it isn't the live cause of duplicate search results — I don't yet know what is.
- **#2 (stale feed entries):** Hypothesized a naive/aware datetime mismatch in the 24-hour cutoff filter in `get_friends_listening_now`. Tested with events 10 minutes and 30 hours old, both in-memory and via a fresh process reading a file-based SQLite DB (to rule out the in-memory identity map masking the real on-disk behavior). The 24-hour filter correctly excluded the 30-hour-old event in both cases, and running it against all 5 seeded users showed no stale entries either. Root cause still unconfirmed.

I'd want a dedicated `test_feed.py` and a closer look at real request-level timing (rather than direct service calls) before trusting a fix for either of these.

## Regression test

I didn't need to add a new regression test for #1 or #5 — both already had a failing test in the repo (`test_streak_increments_on_sunday` and `test_playlist_returns_all_songs`) that was written specifically to catch the bug before it was fixed, and now passes. For #4, there was no existing coverage of the notification service at all, so this is the gap most worth closing:

```python
def test_rate_song_notifies_sharer(app, ...):
    """Rating a friend's song should notify the original sharer, same as adding it to a playlist."""
    # rate a song shared by another user, then assert a "song_rated" notification exists for the sharer
```

I have not added this test file yet — flagging it here as the next thing to do rather than leaving it undocumented.
