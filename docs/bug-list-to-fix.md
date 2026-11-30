# Café Fausse — Restaurant Web Application: Bug List to Fix

This document lists the bugs Fermina found while testing the Café Fausse full-stack web application (github.com/achu44/restaurant-app) on November 25, 2026. Each entry gives the steps to reproduce the bug, its cause and a suggested fix. All three are low severity, and none of them can be triggered through the website.

Follow-up testing later in November 2026, run from Fermina's fork of the team repo (github.com/FerminaQ/restaurant-app), found no new bugs. It covered site navigation to all five pages, bookings for 2 and 6, the newsletter duplicate check, the fully booked time slot and the 17 automated backend tests. The fork has the same code as the team repo, so all three bugs below are still open.

## Bugs at a glance

| # | Bug | Severity | Status |
|---|---|---|---|
| 1 | `seed-demo` crashes when run twice on the same time slot | Low | Open |
| 2 | Decimal guest counts are accepted and silently rounded down | Low | Open |
| 3 | The database's unique-email rule ignores letter case | Low | Open |

## Bug #1: `seed-demo` crashes when run twice on the same time slot

- **Status:** Open (not fixed)
- **Found:** 2026-11-25, during the fully booked slot test
- **File:** `backend/app/cli.py`, `seed_demo` command (around lines 37–38)
- **Severity:** Low. It affects only the demo/test command, not real bookings.

**Steps to reproduce**

```bash
uv run flask seed-demo 2026-12-05T19:30 --leave 1
uv run flask seed-demo 2026-12-05T19:30 --leave 0
```

The second command fails with an `IntegrityError` (`UNIQUE(customer_id, time_slot)`).

**Cause**

Each run numbers its fake guests from 1 again (`demo.guest01…`, `demo.guest02…`). Demo Guest 01 already has a booking in that slot from the first run, so the database rejects a second booking for the same guest at the same time.

**Suggested fix**

When creating demo guests, skip any email that already has a reservation in that time slot, or start the numbering after the demo guests that already exist for it.

**Workaround**

Take the remaining tables through the API instead:

```bash
curl -X POST http://localhost:5001/api/reservations -H "Content-Type: application/json" -d '{...}'
```

## Bug #2: Decimal guest counts are accepted and silently rounded down

- **Status:** Open (not fixed)
- **Found:** 2026-11-25, during API validation testing
- **File:** `backend/app/validation.py`, `clean_guests`
- **Severity:** Low. The website's dropdown only sends whole numbers, so only direct API calls hit it.

**Steps to reproduce**

```bash
curl -X POST http://localhost:5001/api/reservations -H "Content-Type: application/json" \
  -d '{"name":"Val Guest","email":"val.guest@example.com","guests":2.7,"time_slot":"2026-12-07T19:00"}'
```

It returns 201 and saves the booking for 2 guests (reservation 37 in the local test DB).

**Cause**

`int(2.7)` truncates to 2 instead of failing. The string `"2.7"` is rejected, but the number `2.7` is not.

**Suggested fix**

Reject a float whose value isn't a whole number, for example `if isinstance(value, float) and not value.is_integer()`, and return the existing "Number of guests" error.

## Bug #3: The database's unique-email rule ignores letter case

- **Status:** Open (not fixed)
- **Found:** 2026-11-25, during direct SQL constraint testing
- **File:** `backend/app/models.py`, `Customer.email` (constraint `customers_email_key`)
- **Severity:** Low. The app lowercases every email before saving, so it only matters for data added outside the app.

**Steps to reproduce**

```sql
INSERT INTO customers (customer_name, email) VALUES ('Copy', 'DUP.GUEST@example.com');
```

This succeeds even though `dup.guest@example.com` already exists. The same insert in lowercase is correctly rejected.

**Cause**

The `UNIQUE (email)` constraint compares text exactly, so `DUP.GUEST@example.com` and `dup.guest@example.com` count as different. The app also looks customers up by the lowercased email, so a mixed-case row added this way would never be found, and that guest would get a second customer record.

**Suggested fix**

Replace the constraint with a unique index on `lower(email)`, or add `CHECK (email = lower(email))` so mixed-case emails can't be stored.
