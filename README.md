# Local Loop — Habit Tracker

A focused full-stack take-home implementation for timezone-aware daily habits and streaks.

## Stack

- Node.js 22 built-in HTTP server and SQLite (`node:sqlite`)
- SQLite database with SQL migrations executed at startup
- Vanilla, responsive browser UI (no build step)
- Node built-ins for password hashing (`scrypt`) and opaque session tokens

## Run locally

1. Install **Node.js 22.5+**.
2. Copy `.env.example` to `.env` if you want to override the port.
3. Run `npm start`.
4. Open `http://localhost:3000`.

The SQLite file is created at `data/habits.db`. It is intentionally ignored by Git.

## Walkthrough / decisions

### Where local-day logic lives

All calendar-day decisions live in [`src/local-day.js`](src/local-day.js), never in the client:

- `localDateAt()` converts an instant to the user's IANA-zone calendar date.
- `assertIanaTimeZone()` validates a zone at registration.
- `parseLocalDate()` accepts only `YYYY-MM-DD` calendar days.
- `utcInstantForLocalDay()` derives the stored UTC instant (local noon) for a backfilled day, including DST-safe dates.
- `calculateStreaks()` receives local-day strings and computes streaks using UTC calendar arithmetic on those *date labels*—not elapsed timestamps.

The API derives today's local date from the server clock and the authenticated user's stored timezone. The client only displays dates supplied by the API and asks to check in; it never determines whether a streak is live.

### Data model and integrity

`users` holds email, `scrypt` password hash, and a validated IANA timezone. `habits` are owner-scoped. `check_ins` stores both `checked_at_utc` and its immutable `local_day`.

`UNIQUE(habit_id, local_day)` makes one check-in per habit per local calendar day a database invariant, including concurrent requests. Ownership checks are applied before every habit/check-in read and write.

### Streak semantics

`currentStreak` ends at today when today is checked in; otherwise it may end yesterday. Any older gap means `0`. `longestStreak` is the longest run across the full history. Since streaks are computed from all persisted local-day labels on every response, backfills automatically correct both values.

### Authentication

Passwords use `crypto.scrypt` with a random 16-byte salt. Authentication uses a random opaque, HTTP-only, SameSite=Lax cookie backed by a session table with expiry. This is deliberately modest for a take-home; production would add HTTPS-only cookies, CSRF protection for cross-site contexts, rate limiting, email verification, and a session cache/rotation strategy.

## API overview

- `POST /api/auth/register` — `{ email, password, timezone }`
- `POST /api/auth/login` — `{ email, password }`
- `POST /api/auth/logout`
- `GET /api/me`
- `GET, POST /api/habits`
- `GET, PATCH, DELETE /api/habits/:id`
- `GET /api/habits/:id/check-ins`
- `POST /api/habits/:id/check-ins` — optional `{ localDay: "YYYY-MM-DD" }`; omitting it checks in today.

Errors use JSON with a stable `code`, human-readable `message`, and appropriate HTTP status. The check-in endpoint rejects future local days, days before the habit was created, duplicate days, and inaccessible habits.

## Tests

Run `npm test` to verify pure local-day behavior, including the supplied India example, duplicates, gaps, today/yesterday current-streak rules, and DST dates.

For the requested 5–10 minute demo, use the concise [walkthrough script](WALKTHROUGH.md). It covers the UI, database invariant, server-side streaks, and the local-day module.
# habit-tracker-with-streaks
# habit-tracker-with-streaks
