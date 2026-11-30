# Café Fausse: staging test setup

This page records the staging setup Fermina used to verify and validate the Café Fausse web application, and the tests that were run on it. Testing ran in November 2026 from Fermina's fork of the team repo, [FerminaQ/restaurant-app](https://github.com/FerminaQ/restaurant-app). The fork has the same code as [achu44/restaurant-app](https://github.com/achu44/restaurant-app) (commit `2a30e43`).

The full results are in [testing-summary.md](testing-summary.md), and the bugs found are in [bug-list-to-fix.md](bug-list-to-fix.md).

## 1. What "staging" means here

There is no public staging server (see [staging.md](../staging.md)). Staging is a full local copy of the production stack on a Mac laptop, run from the fork:

| Layer | What ran | Address |
|---|---|---|
| Frontend | React 19 + Vite dev server | http://localhost:5173 |
| API | Flask 3 + SQLAlchemy + psycopg 3 | http://127.0.0.1:5001 (Vite proxies `/api` to it) |
| Database | PostgreSQL 16 (Homebrew), database `cafe_fausse` | localhost:5432 |
| Test database | PostgreSQL 16, database `cafe_fausse_test` (used only by pytest) | localhost:5432 |

The restaurant time zone is America/New_York, and the restaurant has 30 tables.

## 2. Setting it up

1. Fork the team repo on GitHub, then clone the fork:

   ```bash
   git clone https://github.com/FerminaQ/restaurant-app.git
   cd restaurant-app
   ```

2. Install the prerequisites with Homebrew (`postgresql@16`, `uv` and `node`), and create the `cafe_fausse` role and the `cafe_fausse` and `cafe_fausse_test` databases. The steps are in [developer-guide.md](developer-guide.md), sections 2 and 4.

3. Set up and start the backend:

   ```bash
   cd backend
   cp .env.example .env
   uv sync
   uv run flask init-db
   uv run flask run
   ```

4. In a second Terminal window, set up and start the frontend:

   ```bash
   cd frontend
   npm ci
   npm run dev
   ```

5. Open http://localhost:5173.

Claude Code (Claude Opus 5.5, medium effort) started both servers and opened localhost:5173. Fermina then checked each page in the browser.

## 3. Tests run

### Manual tests in the browser (Fermina)

| Test | Result |
|---|---|
| Reach all five pages (Home, Menu, Reservations, About Us, Gallery) from the menu bar | Passed |
| Reach the same pages from the footer links | Passed |
| Book a table for 2 guests | Passed: confirmed with a table number and saved in the database |
| Book a table for 6 guests | Passed: confirmed with a table number and saved in the database |
| Tick the newsletter box while booking, then sign up again with the same email in the footer form | Passed: "You're already on our list — thank you!" and no duplicate record |

### Tests run with Claude Code

Fermina directed these tests and checked the results against the Testing Summary.

| Test | Result |
|---|---|
| Fully booked time slot: fill a seating down to one table, take the last table, then try to book | Passed: "All 30 tables are booked for this time. Please choose another time." |
| 10 bookings sent at the same moment for the last free table | Passed: exactly 1 succeeded and 9 were refused, so no table was double-booked |
| 11 invalid rows inserted directly with SQL | Passed: the database rejected all 11 on its own |
| 20+ invalid inputs sent to the API (missing fields, bad email, bad times, guest counts out of range) | Passed, except Bug #2 below |
| Returning customers, same guest booking the same slot twice, cascade delete, data surviving a restart | Passed |
| Dates and opening hours | Passed |
| Speed | Bookings saved in 0.004–0.13 s and newsletter signups in about 0.003 s (requirement: under 2 s) |

### Automated checks

Run on November 29, 2026 from the fork:

```bash
cd backend && uv run pytest        # 17 passed, including a 40-thread overbooking test
cd frontend && npm run lint        # passed
cd frontend && npm run build       # passed
```

All 12 reservation and newsletter requirements in the SRS were met.

## 4. Bugs found

All three are low severity, none can be triggered through the website, and all are still open. Details and suggested fixes are in [bug-list-to-fix.md](bug-list-to-fix.md).

1. `flask seed-demo` crashes when run twice on the same time slot (`backend/app/cli.py`).
2. A decimal guest count such as 2.7 is accepted by the API and saved as 2 (`backend/app/validation.py`, `clean_guests`).
3. The database's unique-email rule ignores letter case (`backend/app/models.py`, constraint `customers_email_key`).

## 5. Resetting staging after testing

Testing leaves test bookings and customers in the database. To clear them before a demo, in `backend/`:

```bash
uv run flask init-db --drop
```

This wipes **all** data and recreates empty tables. To show a nearly full seating in a demo, fill one time slot (a date within 60 days), and run this only once per slot because of Bug #1:

```bash
uv run flask seed-demo 2026-12-05T19:30 --leave 1
```
