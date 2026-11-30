# Café Fausse — Restaurant Web Application: Testing Summary

This document summarizes the testing Fermina carried out in November 2026 on the Café Fausse full-stack web application (github.com/achu44/restaurant-app). The app was run locally from Fermina's fork of the team repo (github.com/FerminaQ/restaurant-app): the React + Vite website, the Flask API and a PostgreSQL 16 database. It covers what was tested, the results, and the bugs found. The setup used is in [staging-test-setup.md](staging-test-setup.md).

## Results at a glance

| Area | Tests | Result |
|---|---|---|
| Site navigation | Menu bar and footer links to all 5 pages | Pass |
| Making a reservation | Bookings for 2 and 6 through the site, stored in the database | Pass |
| Fully booked time slot | Last table taken while a guest is still booking | Pass |
| Duplicate bookings | Same guest, same time | Pass |
| Newsletter signup | New, repeat and invalid emails | Pass |
| Form and API validation | 20+ invalid inputs | Pass, with 1 bug (#2) |
| Database rules | 11 invalid rows inserted directly with SQL | Pass, with 1 bug (#3) |
| Race for the last table | 10 bookings sent at the same moment | Pass |
| Returning customers | Same email, changed details | Pass |
| Deleting a customer | Their reservations are removed too | Pass |
| Restart | Data kept after restarting the API and database | Pass |
| Dates and opening hours | Booking window and seating-time limits | Pass |
| Automated tests | 17 backend tests, frontend lint and build | Pass |
| Demo tooling | `seed-demo` command | Fail, bug #1 |

Bugs are written up in full in [bug-list-to-fix.md](bug-list-to-fix.md).

## Site navigation

- Clicked every link in the menu bar and the footer and reached all five pages: Home, Menu, Reservations, About Us and Gallery.

## Making a reservation

- Booked a table through the Reservations page and confirmed the website showed the assigned table number.
- Booked a table for 2 and a table for 6 through the Reservations page. Both bookings succeeded, and each was given a table number.
- Queried the database to confirm the reservation and the customer record were saved correctly.

## Fully booked time slot

- Filled the Dec 5, 7:30 PM seating until one table was left. The time list showed "7:30 PM (1 left)".
- Filled in the form as one guest, then had a second guest take the last table first.
- When the first guest clicked **Book table**, the server refused the booking (HTTP 409) and the site showed "All 30 tables are booked for this time. Please choose another time." The time list then showed 7:30 PM as fully booked.
- The database showed 30 bookings on 30 different tables, with nothing double-booked.
- This scenario was run with Claude Code, and it passed.

## Duplicate bookings

- A second booking for the same email at the same time was refused with "You already have a reservation at this time."
- This also worked when the email was typed in capitals or with extra spaces.
- The same guest could still book a different time.

## Newsletter signup

- An invalid email was rejected, both on the site and through the API.
- A new email got the thank-you message. Submitting it again, even in capitals, got "You're already on our list."
- A guest who had booked without ticking the newsletter box could subscribe later, and their existing record was updated rather than duplicated.
- Ticked the newsletter box while booking a table, then entered the same email in the newsletter form on another page. The site replied "You're already on our list — thank you!" instead of adding the email a second time.

## Form and API validation

- Submitting the empty booking form highlighted date, time, name and email, each with its own message.
- The API correctly refused:
  - parties of 0, or more than 8
  - past dates, or dates more than 60 days ahead
  - times not on the half hour, and times outside opening hours
  - invalid phone numbers, and names over 120 characters
  - impossible dates (February 30) and badly formatted requests
- A name containing website code was stored as plain text and displayed safely.
- **Bug #2:** a decimal guest count such as 2.7 was accepted and saved as 2.

## Database rules (tested directly with SQL)

These tests bypass the website and API to show the database protects the data on its own.

| Attempted insert | Result |
|---|---|
| Same table twice in one time slot | Rejected |
| Same customer twice in one time slot | Rejected |
| Party of 0, or of 9 | Rejected |
| Table 0, or table 31 | Rejected |
| Reservation for a customer that doesn't exist | Rejected |
| Duplicate email | Rejected |
| Missing email, or missing time slot | Rejected |
| Duplicate email in different capitals | **Accepted (bug #3)** |

## Race for the last table

- Left exactly one table free at Dec 12, 7:00 PM, then sent 10 bookings from 10 different guests at the same moment.
- Exactly one booking succeeded (table 29) and the other nine were refused (HTTP 409).
- The database showed 30 bookings on 30 different tables.

## Returning customers

The same guest booked three times with changed details:

| Booking | Details sent | Saved customer record |
|---|---|---|
| 1st | Name "Return Guest", phone 202-555-0101, no newsletter | Same as sent |
| 2nd | New name, phone 202-555-0202, newsletter ticked | Updated to the new name and phone, subscribed |
| 3rd | No phone, newsletter unticked | Phone kept, still subscribed |

The newest details replace the old ones, a blank field doesn't erase saved information, and unticking the box doesn't unsubscribe anyone.

## Deleting a customer

- Deleted a customer who had 3 reservations. All 3 reservations were removed automatically.

## Restart

- Recorded 69 customers and 69 reservations, then stopped the API and restarted PostgreSQL.
- After both came back up, there were still 69 customers and 69 reservations, and existing bookings were unchanged.

## Dates and opening hours

| Test | Result |
|---|---|
| Day 60 (Jan 24, 2027) | Booked |
| Day 61 (Jan 25, 2027) | Refused: "Reservations open 60 days in advance" |
| Monday–Saturday last seating, 10:00 PM | Booked |
| Monday–Saturday 10:30 PM, and 4:30 PM | Refused |
| Sunday last seating, 8:00 PM | Booked |
| Sunday 8:30 PM | Refused |
| Earlier today, and yesterday | Refused: "That time has already passed" |

Times use the restaurant's own time zone (Eastern, Washington, DC), so seatings that have passed in DC are closed even if they haven't passed where the tester is.

## Automated tests

- All 17 backend tests pass, including one that sends many bookings at once to check that no table is double-booked.
- The frontend passes its code check (lint) and its production build.
- Re-ran on November 29, 2026 from Fermina's fork (github.com/FerminaQ/restaurant-app): all 17 backend tests passed again, and so did the frontend lint and build.

## Requirements check

Each reservation and newsletter requirement in the Café Fausse Software Requirements Specification (SRS) was checked against the test results above.

| Requirement | Status | How it was verified |
|---|---|---|
| **FR-6:** Form with time slot, guests, name, email and optional phone | Met | All fields present; phone optional; blank required fields each show an error |
| **FR-7:** Time slot must be valid and available | Met | Past, off-hours, off-grid and beyond-60-day times refused; full slots shown as fully booked |
| **FR-8:** Assign a random table from 30 | Met | Tables assigned at random (e.g. 14, 2, 27 in one slot); database only allows tables 1–30 |
| **FR-9:** Success message, or error when fully booked | Met | Booking shows the table number; full slot shows "All 30 tables are booked" |
| **FR-15:** Email signup with format validation | Met | Invalid emails rejected on the site and API; repeats get "already on our list" |
| **FR-16:** Emails stored in the database | Met | Saved as `newsletter_signup = true`; existing customers updated, not duplicated |
| **FR-17:** Customers and Reservations tables | Met | Both tables have every listed column |
| **FR-18:** Flask adds customers, checks availability, assigns a table, returns a message | Met | Covered by all booking tests |
| **NFR-2:** Form submissions processed within 2 seconds | Met | Bookings 0.004–0.13 s; signups 0.003 s |
| **NFR-5:** No double bookings or overbookings | Met | 10 simultaneous bookings for the last table: exactly 1 succeeded; database rejects double-booked tables |
| **NFR-6:** Failures handled in a user-friendly way | Met | Every error is a plain-English message |

All testing was on a local setup, which the SRS allows. The three open bugs don't block any requirement, because none of them can be triggered through the website. Requirements unrelated to the database, such as page content, cross-browser support and mobile layout, were outside the scope of this testing.

## Bugs found

| # | Bug | Severity | Status |
|---|---|---|---|
| 1 | `seed-demo` crashes when run twice on the same time slot | Low | Open |
| 2 | Decimal guest counts are accepted and rounded down | Low | Open |
| 3 | The database's unique-email rule ignores letter case | Low | Open |

None of these affect guests using the website normally. Steps to reproduce, causes and suggested fixes are in [bug-list-to-fix.md](bug-list-to-fix.md).

## Not yet tested

- Resetting the database from scratch with `flask init-db --drop`. This is the first step of the demo script, and it wipes all test data, so it should be run just before recording the demo.
