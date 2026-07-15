# PR Response Doc — CineLog Watchlist Feature

## AI Usage
I used an AI assistant (Claude) throughout, always verifying its output against
the actual code and by running tests. Specific uses:

- **Codebase orientation.** Before reading the PR comments, I had it summarize
  `models.py`, `services/collection_service.py`, and `tests/test_collection.py` —
  what each is responsible for and how they relate. I confirmed every claim
  against the files (e.g., that `add_to_collection` does a two-step guard:
  `FilmNotFoundError` then `AlreadyInCollectionError`).
- **Understanding the dedup pattern (Comment 2).** I asked it to walk through
  `add_to_collection()` step by step and say what it returns when the film
  doesn't exist, then wrote my own `add_to_watchlist` dedup guard modeled on
  that pattern rather than pasting generated code.
- **Test structure (Comment 3).** I asked what pattern `test_collection.py`
  follows so I could reuse the same fixtures/assertions for
  `test_add_to_watchlist_nonexistent_film_raises`.
- **Stress-testing the design arguments (Comments 4 & 5).** After drafting the
  visibility position (default `public`), I asked the AI to argue the other side.
  It raised the privacy-by-design / GDPR counter and the point that
  "defaults dominate" cuts *both* ways (a public default also exposes users
  without a deliberate choice). That was a real gap, so I revised: I added the
  distinction between watchlist *intent* vs. the more-revealing *ratings* the
  collection already stores, and leaned on per-entry control + onboarding
  disclosure instead of a blanket-private default. For Comment 5 the AI's
  pushback (recency doesn't solve "find an old title") is why I explicitly noted
  client-selectable sort as a follow-up rather than claiming recency is complete.
- **Verification.** I used it to sanity-check that my commit messages follow the
  Conventional Commits spec and to help script the end-to-end curl checks — but
  the pass/fail evidence in this doc comes from actually running `pytest` and
  `curl`, not from the AI's say-so.

## Comment 1 — Rename
**What I did:** Renamed `save_to_watchlist()` to `add_to_watchlist()` in
`services/watchlist_service.py` so the watchlist service matches the
`add_to_<noun>` verb convention already used by `add_to_collection()` in
`services/collection_service.py`. I also updated the docstring's first line
("Save a film…" → "Add a film…") for consistency.

**Where I found the call sites:** Before renaming I ran a project-wide search
for the old name — `git grep -n "save_to_watchlist"` — which returned exactly
three hits: the definition in `services/watchlist_service.py`, and the `import`
plus the call inside `routes/watchlist/watchlist.py`. That route was the only
caller. I updated the import and the call, then re-ran `git grep save_to_watchlist`
and confirmed it returned **nothing**, so no reference was missed.

**How I verified:** `git grep save_to_watchlist` → no matches; imported the app
factory (`create_app`) to confirm the blueprint still loads with the new name;
and ran `pytest tests/ -v` (4 passed) to confirm nothing broke.

## Comment 2 — Deduplication
**What I did:** `add_to_watchlist()` previously created a `WatchlistEntry`
unconditionally, so calling it twice with the same `(user_id, film_id)` inserted
duplicate rows. I added a deduplication guard modeled on `add_to_collection()`.

**What the logic does:** after the existing `FilmNotFoundError` check, it queries
for an existing entry —
`WatchlistEntry.query.filter_by(user_id=user_id, film_id=film_id).first()` — and
if one is found it raises a new `AlreadyInWatchlistError` instead of inserting a
second row. Only when no existing entry is found does it create and commit the
new `WatchlistEntry`. So on a duplicate add, no row is written and the caller
gets a clear, catchable exception (the route can map this to an HTTP 409).

**Pattern I followed:** I read `add_to_collection()` in
`services/collection_service.py` first. It does the same two-step guard —
`Film.query.get()` → `FilmNotFoundError`, then a `filter_by(user_id, film_id)
.first()` existence check → `AlreadyInCollectionError`. I mirrored that
structure exactly, defining `AlreadyInWatchlistError` in the watchlist service
the same way `AlreadyInCollectionError` is defined in the collection service.

**How I verified:** wrote a throwaway script that adds the same film twice —
the second call raised `AlreadyInWatchlistError`, and
`WatchlistEntry.query.filter_by(...).count()` stayed at **1** (no duplicate
row). Full suite still passed.

## Comment 3 — Missing test
**What I did:** Created `tests/test_watchlist.py` and added
`test_add_to_watchlist_nonexistent_film_raises`.

**What the test checks:** it calls `add_to_watchlist()` with a `film_id` that
has no matching `Film` row (a fake UUID, `"00000000-0000-0000-0000-000000000000"`)
and asserts that it raises `FilmNotFoundError` — i.e., the missing-film case is
caught in the service layer rather than surfacing as a raw database error.

**Which test I modeled it after:** `test_add_to_collection_nonexistent_film_raises`
in `tests/test_collection.py`. I reused that file's fixture structure verbatim —
the `app` fixture (in-memory SQLite), `sample_user` (returns `user.id`), and
`sample_film` (returns `film.id`) — and the same `pytest.raises(...)` assertion
style, so the two suites stay consistent.

**How I verified:** `pytest tests/test_watchlist.py -v` → 1 passed; full suite
`pytest tests/ -v` → 5 passed.

## Comment 4 — Default visibility
**My position:** Keep `public=True` as the default for a new `WatchlistEntry`.

**Reasoning (specific to CineLog):** CineLog is a *social* film platform — it
already aggregates `average_rating` across users and is built around discovery,
not just private logging. Within that platform, the watchlist and the collection
carry very different kinds of data. The **collection** records films a user has
*watched and rated* — that's a judgment ("I gave this 1 star"), and ratings are
the more revealing, more personal signal. The **watchlist** records only *intent
to watch*. Intent is the lowest-stakes, most naturally shareable signal on the
platform, and it's exactly what powers the social loop CineLog exists for:
"three of your friends also want to watch this," shared watch-nights, and
recommendations seeded from what people plan to see. Because defaults dominate
real behavior — most users never change them — a `public` default is what
actually keeps that discovery flywheel fed. A `private` default would strand the
platform's most shareable content behind an opt-in almost nobody flips, starving
the discovery features that are the reason to build a social film app at all.

**Tradeoff acknowledged:** The other option, `private` by default, optimizes for
consent and privacy-by-design — the user publishes nothing until they explicitly
choose to. That's the right default when the data is sensitive by nature, and I
take the strongest form of that counterargument seriously: a watchlist *can* be
sensitive (planning to watch films tied to a health condition, sexuality, a
breakup), and "defaults dominate" cuts both ways — a public default also means
many users are exposed without a deliberate choice. I still land on `public`
**for this specific data type** because (a) intent-to-watch is materially less
revealing than the ratings CineLog already stores, and (b) the sensitivity case
is better handled with *granularity* than with a blanket-private default: the
per-entry `public` flag already exists, so a user can mark an individual film
private, and onboarding should state plainly that the watchlist is public. In
other words, I'd rather ship a discovery-positive default plus per-item control
and a clear disclosure than hide the platform's best social signal behind a
default switch most users never touch. If CineLog later added genuinely
sensitive categories, I'd revisit this.

## Comment 5 — Sort order
**My position:** Switch the default from alphabetical (`Film.title.asc()`) to
**date-added, newest first** (`WatchlistEntry.date_added.desc()`). I implemented
this — see commit `fix: sort watchlist newest-first and resolve films correctly`.

**Reasoning (how CineLog users interact with a watchlist):** A watchlist isn't a
reference index; it's a *decision queue* — "what should I watch next." Users grow
it by appending films they just heard about (a trailer, a friend's rec, a review),
and they often watch something soon after adding it. For that behavior, the most
recently added film is the one most top-of-mind, so newest-first puts the highest-
signal item where the eye lands. Alphabetical order optimizes for a *different*
task — locating a title you already know the name of — which is a lookup pattern,
not the "help me decide" pattern a watchlist is actually used for. Ordering by
title also produces an arbitrary result for decision-making: there's no reason
*Amélie* should rank above *Zodiac* when I'm deciding what to watch tonight.

**Engagement with the reviewer's point:** I agree with the maintainer's core
claim ("most users want to see what they added recently") — and I'd add a second
argument they didn't raise that makes the case stronger: **consistency**. The
codebase already sorts `get_collection()` by `date_added` descending. Leaving the
watchlist alphabetical would make CineLog's two user-facing film lists behave
differently for no good reason, which is a usability and maintenance cost. So
this isn't just deferring to the maintainer — the existing house convention
independently points the same way. Where I'd push back slightly is on treating
recency as a *complete* answer: for a large, long-lived watchlist, neither recency
nor alphabetical solves "find that one film I added months ago" or "what's been
rotting on my list forever." The right long-term answer is a client-selectable
`sort` parameter (recency as the default, with title and oldest-first as options).
I implemented recency-desc now as the sensible default and would propose
selectable sort as a follow-up rather than blocking this PR on it.

## Comment 6 — Rebase
**What conflicted:** The `feature/watchlist` branch was written *before* main's
`refactor: migrate film IDs from integer to UUID`. The conflict was integer vs.
UUID film IDs: on the feature branch `Film.id`, `CollectionEntry.film_id`, and
`WatchlistEntry.film_id` were `db.Integer`, while on main they are `db.String(36)`
UUIDs. Notably, main's refactor also *removed* the `WatchlistEntry` model from
`models.py` entirely (that model only ever lived on the feature branch). Because
none of my feature commits modified `models.py`, `git rebase origin/main` replayed
cleanly with **no textual merge markers** — but that's exactly what made the
conflict sneaky: afterward `models.py` was main's UUID version with no
`WatchlistEntry`, so `services/watchlist_service.py`'s
`from models import Film, WatchlistEntry` raised `ImportError`, and the watchlist
docstrings/route still described integer film IDs.

**How I resolved it:** I re-added the `WatchlistEntry` model to `models.py` with
`film_id = db.Column(db.String(36), db.ForeignKey("film.id"))` — a UUID matching
`Film.id` and `CollectionEntry.film_id` — plus its `user_id`, `date_added`, and
`public` columns and `to_dict()`. I updated the integer references in
`add_to_watchlist`'s docstring (`film_id (int)` → `film_id (str): UUID`) and the
route body doc (`{"film_id": <int>}` → `{"film_id": "<uuid>"}`). This is the
commit `fix: restore WatchlistEntry as UUID after rebasing onto main`.

**How I verified no conflict remains:** (1) `git status` clean, no rebase in
progress; (2) `git log --oneline --graph` shows a **linear** history with no
"Merge branch" commits; (3) the app factory imports without error; (4)
`git grep -nE "Integer" -- models.py services/watchlist_service.py routes/watchlist/`
finds no integer film-ID references in watchlist code; (5) full suite
`pytest tests/ -v` passes (5/5); (6) an end-to-end test client run exercises the
endpoints against UUID film IDs (add → 201, duplicate → 409, unknown → 404).

## Commit History (screenshot)
`git log --oneline` on `feature/watchlist` — eight conventional commits, one
logical change each, linear history with **no merge commits** (the four dimmed
commits at the bottom are the pre-existing `main` history this branch is rebased
onto):

![git log --oneline on feature/watchlist](git-log-screenshot.png)

```
08b1843 fix: map watchlist service errors to HTTP 404 and 409
3d3ebc4 fix: restore WatchlistEntry as UUID after rebasing onto main
29e8752 fix: sort watchlist newest-first and resolve films correctly
7ef3ffd test: add test for nonexistent film_id in add_to_watchlist
01e51af fix: add deduplication check to prevent duplicate watchlist entries
58c0014 fix: rename save_to_watchlist to add_to_watchlist per naming convention
7258c9c fix: update film retrieval method to use db.session.get in collection and watchlist services
79b9f74 feat: add watchlist service and endpoints
```
A ninth commit — `docs: add pr-response.md and git-log screenshot` — is added on
top of these; it carries this document and the screenshot image itself, so it
isn't visible in its own screenshot.

## PR Description

### What the watchlist feature does
Adds a **watchlist** to CineLog — a list of films a user wants to watch later.
It is separate from the **collection** (films already watched and rated). A
`WatchlistEntry` links a user to a film and records when it was added and whether
it is public. Two endpoints, backed by `services/watchlist_service.py`:

- **`POST /watchlist/<user_id>/add`** — body `{"film_id": "<uuid>"}`. Adds the
  film and returns `201` with the new entry. Returns `404` if the film doesn't
  exist, `409` if it's already on the user's watchlist (deduplicated in the
  service via `AlreadyInWatchlistError`), and `400` if `film_id` is missing.
- **`GET /watchlist/<user_id>`** — returns the user's watchlist as a JSON list of
  films, each with `date_added` and `public`, ordered newest-first.

### Design decisions
1. **Default visibility → `public=True`.** New watchlist entries are public by
   default because "intent to watch" is CineLog's most shareable, lowest-stakes
   social signal (less revealing than the ratings the collection already stores),
   and defaults drive the discovery loop the platform is built around. The
   privacy tradeoff is handled with granularity (the per-entry `public` flag) plus
   clear onboarding disclosure rather than a blanket-private default.
2. **Sort order → date-added, newest-first.** A watchlist is a "what to watch
   next" queue, so the most recently added film is the most relevant; this also
   matches `get_collection()`'s existing newest-first ordering. (Selectable sort
   is noted as a future enhancement.)

### How to test it manually
1. Set up and install deps:
   ```bash
   python -m venv .venv && source .venv/bin/activate
   pip install -r requirements.txt
   ```
2. **Port note:** `python app.py` serves on port **5000**, but on macOS the
   AirPlay Receiver (ControlCenter) usually occupies 5000 and will answer with
   spurious `404`s. Either disable *System Settings → General → AirDrop & Handoff
   → AirPlay Receiver*, or run on another port:
   ```bash
   python -c "from app import create_app; create_app().run(port=5055)"
   ```
3. There is no user/film creation endpoint (films are seeded, read-only), so
   seed a user and two films and note the printed IDs:
   ```bash
   python -c "
   from app import create_app, db
   from models import User, Film
   app = create_app()
   with app.app_context():
       u = User(username='ada', email='ada@example.com')
       f1 = Film(title='Dune', year=2021, genre='Sci-Fi')
       f2 = Film(title='Arrival', year=2016, genre='Sci-Fi')
       db.session.add_all([u, f1, f2]); db.session.commit()
       print('USER', u.id); print('DUNE', f1.id); print('ARRIVAL', f2.id)
   "
   ```
4. With the server running, exercise the endpoints (substitute the IDs above):
   ```bash
   # Add Dune, then Arrival  -> 201 each
   curl -i -X POST http://127.0.0.1:5055/watchlist/<USER>/add \
        -H 'Content-Type: application/json' -d '{"film_id":"<DUNE>"}'
   curl -i -X POST http://127.0.0.1:5055/watchlist/<USER>/add \
        -H 'Content-Type: application/json' -d '{"film_id":"<ARRIVAL>"}'
   # Add Dune again          -> 409 (deduplicated)
   curl -i -X POST http://127.0.0.1:5055/watchlist/<USER>/add \
        -H 'Content-Type: application/json' -d '{"film_id":"<DUNE>"}'
   # Unknown film            -> 404
   curl -i -X POST http://127.0.0.1:5055/watchlist/<USER>/add \
        -H 'Content-Type: application/json' -d '{"film_id":"00000000-0000-0000-0000-000000000000"}'
   # Missing film_id         -> 400
   curl -i -X POST http://127.0.0.1:5055/watchlist/<USER>/add \
        -H 'Content-Type: application/json' -d '{}'
   # View watchlist          -> 200, Arrival first (newest), each with "public": true
   curl -s http://127.0.0.1:5055/watchlist/<USER>
   ```
5. Or just run the automated suite:
   ```bash
   pytest tests/ -v
   ```

**Expected results:** adds return `201`; the duplicate add returns `409`; an
unknown film returns `404`; a missing `film_id` returns `400`; and the GET lists
both films newest-first (Arrival before Dune) with `"public": true`.
