# The Archive (zjaylewis94.github.io)

The front door of Zach's library, served at https://zjaylewis94.github.io/.
It's a launcher, not an app: shelves of book spines. Each spine opens a live app
(`kind: "app"`, has a `url`) or points to a Claude project (`kind: "chat"`).
It has no data and no sync.

## The file
- `index.html` is the whole site: a single self-contained file, vanilla JS, no build step. Keep it that way.
- Shelves live in `DEFAULT_BOOKS` in `index.html`. Book fields: `title`, `kind`, `emblem`, `color` (hex), `url`, `h` (spine height px), `lean`.
- `kind`: `app` (opens `url`), `chat` (a Claude project; no link yet), `soon` (not written yet; faded spine), `private` (kept off the web).
- Subroutine isn't on a shelf. It's the hub plate under the title, matching Zach's notepad, where Subroutine sits above every shelf.
- "Edit the shelves" saves an override in that browser's localStorage (`archive_books`). That override hides later changes to `DEFAULT_BOOKS` on that device.
- The page is public. Only titles and links go on it, never private content.

## The library (repos)
New repos use underscores (Zach's preference). Older ones keep their names.

| Book | Repo | Status (Sep 27, 2026) |
|---|---|---|
| The Archive (this) | `zjaylewis94.github.io` (public) | Front door |
| Subroutine (planner) | `SUBROUTINE` (public) | Live; its data syncs to the private `subroutine-data` repo |
| Proving Grounds (workouts) | `hybrid-warrior` (public) | Live. Renamed from Hybrid Warrior on Nov 9, 2026 (the repo and address kept the old name). Until BCT (Jan 25, 2027) it runs the Road to BCT, four phases: Hybrid Warrior → Black Ops → The Forge → Future Soldier; it opens on the current phase |
| Teacher Book | `teacher_book` (public) | Live at /teacher_book/. Sync data goes to private `subroutine-data` |
| Coaching Book | `coaching_book` (public) | **One book, two sections.** `index.html` is a cover page linking `ramona_head_coach.html` (Head Coach HQ) and `sprint_coach_packet_v3.html` (Sprints & Hurdles). Merging them into one app is still to do |
| Cook Book | `cook_book` (public) | Live at /cook_book/ (Oct 2026): meal plan, recipe catalog, Sunday shopping list. Data in localStorage `cookbook_v1` |
| Codex (Project Genesis) | `codex` (private) | **Codex 3.0** live at /codex/ (Dec 27, 2026; 2.0 from Oct 2026). Only the app shell is here, in `codex/index.html`, a copy of `codex`'s `index.html`; keep them identical. The story stays in the private repo and loads with Zach's token. Pages stays off on `codex` |
| Raminations | `Ramination` (private) | Set up Nov 2, 2026: Rammy animated Shorts, built as code (HTML + Playwright + ffmpeg) by Codex and Claude from one shared Google Drive (`teacher_book/ramination`). The spine links to the repo, which only Zach can open. Episode 1 (Color Wheel) is Codex's first task |
| Planner data | `subroutine-data` (private) | `subroutine_data.json`; per-book to-do lists planned at `books/<id>.json` |
| (retired) | `life-os` (private) | July attempt; don't build on it |

**Priority:** Teacher Book → Coaching Book → Raminations and Codex (tied).

**Raminations** is a planned series of short animated lessons (TikTok / YouTube Shorts) narrated by a mascot, **Rammy**,
teaching art techniques and track drills. It pulls from both the Teacher and Coaching books.

Current shelves (Sep 28): **Educator** Teaching · Coaching · Raminations (repo link) — **Life Admin** Proving Grounds (was Hybrid Warrior) · Cook Book · Life Admin (private) · Army / OCS (chat) — **Art Studio** Steez Bank (soon) · Sketch Book (soon) — **Genesis** Codex (app, /codex/).
Army / OCS isn't on the notepad; it stays until Zach decides. Figma Boards was removed on Dec 11, 2026 (`loadBooks` drops it from saved shelves too).

Not yet made: Life Admin (private; `lifeadmin_book.html` is in Drive), Sketch Book, and **Steez Bank** (art ideas sorted by medium).

Shelves in Zach's notepad plan: **Educator** (Teacher, Coaching, Raminations), **Life Admin** (Workout, Cook, Life Admin), **Art Studio** (Steez Bank, Sketch Book), **Genesis** (Codex). Side notes: a consistent theme across books, and a cover page for each.

## Reference material
Google Drive → `The Library/` holds one folder per shelf and one per book, plus a `START HERE` to-do doc. Read a book's folder before building it.
- Source art (PSDs, full-res PNGs) stays in Drive. GitHub rejects files over 100 MB; books get web-size exports only.
- Coaching material is in Drive under `Educator/coaching_book/` (`head_coach` + `sprint+hurdle_coach`), matching the one Coaching Book.
- `teacher_book/ramhaus/` in Drive is this school year's curriculum: everything Zach uses as an art teacher.
- Before anything from Drive goes into a public repo, check it for student or athlete names.

## How we work
- One repo per book. The app shell is public; anything private (story text, student or athlete names) goes in the private data repo and loads with the user's token.
- Work on a branch and open a PR. The user merges from their phone. Don't push to `main`.
- Say "ready to merge" only when a PR is finished.
- Every book lives on one address (zjaylewis94.github.io), so they share one localStorage space (about 5 MB). Each book needs its own
  unique keys (e.g. `sub_v5`, `teacher_book_v1`), and sync must default to the private `subroutine-data` repo, never a public one.
- Before opening a PR, check the page in headless Chromium (Playwright is installed) at 390px and 1280px wide, with no page errors.
