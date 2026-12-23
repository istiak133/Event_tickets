# E05 — Dashboards, stats and history

| Field | Value |
|---|---|
| Epic ID | E05 |
| Owner | Both repos: `istiak133/Event_tickets-server` (stats and list APIs) and `istiak133/Event_tickets` (dashboard pages) |
| Depends on | E02 (dashboard shell, role menus, admin API pattern), E03 (`events` table and organizer pages), E04 (`bookings` and `payments` tables, booking status flow) |
| Sprint | S3 (24 December 2026, early afternoon, first part) |
| Features | F05.01 Stats APIs · F05.02 Attendee booking history · F05.03 Organizer bookings and check-in page · F05.04 Admin payments and events pages · F05.05 Overview pages with stat cards and one chart |
| Release gate | E06 starts only when every dashboard overview shows real numbers from the database (AC05.05.01) and the admin payments page lists Tanvir's payment (AC05.04.01). |
| Brief items | R1.3, R4.4 |
| Source documents | `_Web Instructor Trainee.pdf`, `epic-writing-rules.md`, [README.md](README.md) (the epic index), [E04-booking-and-payment.md](E04-booking-and-payment.md) |

---

## 1. The story so far

Nusrat has published "Dhaka Tech Fest 2026": 100 seats at 500 BDT each. Tanvir opened the event, booked 2 tickets, and paid 1,000 BDT through Stripe in test mode. The server verified the payment with Stripe, set his booking to `PAID`, and wrote one row to `payments`. The event now has 98 available seats.

What earlier epics have built:

- **E00:** two repos with protected `main` branches, CI, and live client and server.
- **E01:** registration, email and Google login, the JWT in an httpOnly cookie, and `verifyToken` plus `verifyRole` (with the aliases `verifyAttendee`, `verifyOrganizer` and `verifyAdmin`).
- **E02:** `/dashboard` sends each role to its own dashboard with its own menu: Attendee (Overview, My bookings), Organizer (Overview, My events, Bookings), Admin (Overview, Users, Events, Payments). The admin can list users, change roles and block users. The **Overview pages still show placeholder stat cards** with fixed dashes instead of numbers.
- **E03:** the `events` table, organizer create, edit and delete with ownership checks, and the public listing with search, filter, sort and pagination.
- **E04:** the `bookings` and `payments` tables, the seat hold that never oversells, Stripe Checkout, server-side verification, and the status flow `PENDING → PAID → COMPLETED` or `PENDING → CANCELLED`.

What is still broken or missing for the user:

- Tanvir paid, but no page lists his bookings. He can only see one booking, on its success page, right after paying.
- Nusrat cannot see who bought tickets to her event, so she cannot check anyone in. The `PATCH /api/bookings/:id/complete` route exists but has no screen.
- The admin cannot see any payment. Stripe's dashboard shows it, but our app does not.
- Every Overview page shows dashes, so the brief's "real data, including at least one stats overview" (R1.3) is not met.

---

## 2. What this epic is about

### The problem

All the data exists in the database, but nobody can see it. The brief asks for two things that E04 does not deliver. Each dashboard must show real numbers with at least one stats overview (R1.3). Users must see their booking history with payment status, and the admin must see all payments (R4.4).

### Why now

Stats count bookings and payments, so they cannot come before E04 created those tables. They also must come before E06. E06 polishes and checks every page on mobile, tablet and desktop, and it seeds demo data. Both need these pages to exist first.

### What we will solve

1. Three stats routes, one per role, that compute counts and totals from the database on every request.
2. An attendee booking history with the payment status of each booking, filterable by status and paged.
3. An organizer bookings page that lists bookings for the organizer's own events only, with a check-in button.
4. An admin payments page that lists every verified payment, and an admin events page that lists every event.
5. Real stat cards on every Overview page, plus one bar chart for the organizer and one for the admin.

### What we will NOT do

| Not in E05 | Done in |
|---|---|
| Full responsive check at 375, 768 and 1280 px across all pages | E06 — [E06-polish-and-submission.md](E06-polish-and-submission.md) |
| A shared set of loading skeletons, empty-state components and error pages for the whole app (E05 adds simple states to its own pages only) | E06 — [E06-polish-and-submission.md](E06-polish-and-submission.md) |
| Demo data with many events and bookings, so the charts look full | E06 — [E06-polish-and-submission.md](E06-polish-and-submission.md) |
| Refunds, payouts to organizers, CSV export | Out of scope |
| Charts over time (revenue per day, per week) | Out of scope; optional bonus in E06 only if time is left |

---

## 3. Epic goal and what "done" looks like

**Goal:** Every role's dashboard shows real numbers from the database. Tanvir sees his booking history with payment status, Nusrat sees and checks in the bookings for her own events, and the admin sees every payment.

**Done looks like:**

1. Logged in as Tanvir, `GET /api/stats/attendee` returns `ticketsBought: 2` and `totalSpentMinor: 100000`, and his Overview page shows "Tickets bought: 2" and "Total spent: BDT 1,000.00".
2. Logged in as Nusrat, `GET /api/stats/organizer` returns `ticketsSold: 2`, `revenueMinor: 100000` and `seatsRemaining: 98`, and her Overview page shows a bar chart with one bar of height 2 for "Dhaka Tech Fest 2026".
3. Logged in as the admin, `GET /api/stats/admin` returns `revenueMinor: 100000` and `bookingsByStatus.PAID: 1`, and the Payments page lists exactly one payment: Tanvir, "Dhaka Tech Fest 2026", BDT 1,000.00.
4. Tanvir's "My bookings" page shows one row with status `PAID` and payment status "Paid".
5. Nusrat clicks "Check in" on Tanvir's booking. The row changes to `COMPLETED`, and her "Tickets sold" stays at 2.
6. A second organizer gets an empty list from `GET /api/organizer/bookings`, even when they pass Nusrat's event ID.
7. Tanvir calling `GET /api/stats/admin` gets `403 {"error":"Forbidden"}`.

---

## 4. Before you start, learn these

Each concept below only uses ideas from the rows above it.

| Concept | Plain meaning | Needed by |
|---|---|---|
| Aggregate query | A query that turns many rows into one summary value: a count, a sum, an average. Example: `SUM(quantity)` over Tanvir's paid bookings gives `2`. Prisma offers `count`, `aggregate` (with `_sum`, `_count`) and `groupBy`. | T05.01.02 |
| Group by | An aggregate split into one result per group. Example: counting bookings grouped by `status` gives one count per status: `PAID: 1`, `PENDING: 0`, and so on. | T05.01.04 |
| Relation filter | A condition on a related table inside a query. Example: "bookings whose event's `organizer_id` is Nusrat's ID". Prisma writes this as a nested `where` on the relation. The database joins the two tables. | T05.01.03 |
| Ownership filter | A relation filter or `where` condition, built from `req.user.id`, that limits a list to rows the user owns. It is part of the query itself, so rows the user does not own never leave the database. | T05.03.01 |
| Minor units | Money stored as a whole number of the smallest unit (poisha for BDT, cents for USD). 1,000 BDT is stored as `100000`. Whole numbers avoid rounding errors that decimal fractions cause. Fixed in the index and used since E03. | T05.01.02 |
| Derived value | A value computed from other stored values when it is needed, instead of being stored in its own column. Example: "payment status" is derived from booking status. | T05.02.01 |
| Offset pagination | Returning a list one page at a time with `page` and `limit`. The query skips `(page − 1) × limit` rows and takes `limit` rows. Every list in this project answers `{items, total, page, limit, totalPages}` (from E02). | T05.02.01 |
| Database index | An extra structure the database keeps for a column, so a lookup by that column does not have to read every row. Without one, "all bookings of attendee X" reads the whole `bookings` table. | T05.01.01 |
| `Intl.NumberFormat` | The browser's built-in tool for formatting numbers and money for a language and region. Example: formatting `1000` as BDT gives "BDT 1,000.00" (the exact symbol depends on the locale and is **to be verified** in the browser). | T05.05.01 |
| Client component | A Next.js component marked `"use client"` that runs in the browser. It is needed for anything with state, effects or browser-only libraries. | T05.05.02 |
| Recharts | A React library for charts. A chart is built from components such as `BarChart`, `Bar`, `XAxis`, `YAxis` and `Tooltip`. It runs only in the browser, so it lives in a client component. | T05.05.02 |
| Stat card | A small box on a dashboard that shows one label and one number, for example "Tickets sold — 2". | T05.05.01 |

---

## 5. What is real and what is a placeholder

| Part | What it is in E05 | Becomes real in |
|---|---|---|
| Stats routes | Real: computed from the database on every request | — (kept as is) |
| Overview stat cards | Real numbers (they replace E02's placeholder dashes) | — |
| Charts | Real, but with the running example only one bar is non-zero | E06 (the demo seed adds 6–9 events and bookings, so the charts show real variety) |
| Loading, empty and error states on E05 pages | Simple text versions ("Loading…", "No bookings yet", "Could not load bookings") | E06 (shared skeleton, empty-state and error components across the whole app) |
| Layout on small screens | Tables scroll sideways on narrow screens | E06 (checked at 375, 768 and 1280 px; tables become cards on mobile where needed) |
| Payments in the admin list | Real rows from `payments`, made by Stripe **test** mode | — (test mode is what the brief asks for) |
| Server tests for stats | Use rows the test inserts itself, not the demo seed | — |

---

## 6. Decisions to make (ADRs)

Every choice below is **proposed, decided in an ADR** during this epic and saved in `docs/adr/`.

| ADR ID | Decision | Proposed choice | Main alternative | Why |
|---|---|---|---|---|
| ADR-E05-1 | How stats are computed | Compute on every request with aggregate queries | Store counters (for example `tickets_sold` on `events`) and update them when a booking changes | Stored counters must be updated in every place that changes a booking: hold, pay, cancel, expiry, complete. Missing one place makes the numbers wrong without any error. Our data is small (hundreds of rows), so aggregate queries return quickly. With indexes (T05.01.01) they stay quick well past that size; the exact point where they become slow is not measured and is out of scope. |
| ADR-E05-2 | Which statuses count as "sold" and as revenue | `PAID` and `COMPLETED` only | Also count `PENDING` | A `PENDING` booking is only a hold. It may expire or be cancelled, and its money has not arrived. `COMPLETED` is a `PAID` booking that was checked in, so its money did arrive. `CANCELLED` was never paid, because `PAID` cannot be cancelled (E04). |
| ADR-E05-3 | Where revenue comes from | Sum of `payments.amount_minor` | Sum of `bookings.total_minor` for `PAID` and `COMPLETED` bookings | A `payments` row exists only for a payment the server verified with Stripe. E04 writes it in the same transaction that sets the booking to `PAID`, so both sums must be equal. Summing `payments` counts what was actually paid. AC05.01.04 checks that both sums match. |
| ADR-E05-4 | How "payment status" is stored | Derived from booking status: `PENDING` → "Awaiting payment", `PAID` and `COMPLETED` → "Paid", `CANCELLED` → "Not paid" | A separate `payment_status` column on `bookings` | A second column could disagree with `status`. With E04's status flow, booking status already tells us everything about payment. |
| ADR-E05-5 | Chart library | Recharts | Chart.js with `react-chartjs-2` | Recharts charts are plain React components with props, which is easier to read and explain. Chart.js draws on a canvas through a wrapper and a separate registration step. |
| ADR-E05-6 | Where money is formatted | On the client with `Intl.NumberFormat`; the API always returns minor units plus a `currency` field | The API returns ready-made strings such as `"BDT 1,000.00"` | Numbers stay numbers in the API, so they can be summed, sorted and charted. Formatting belongs to the screen that shows them. |
| ADR-E05-7 | How organizers are kept to their own bookings | The ownership filter is always part of the query. An `eventId` the organizer does not own gives an empty list. | Look up the event first and return 403 if it is not theirs | One query path, no extra lookup, and the answer does not reveal whether another organizer's event ID exists. |

---

## 7. Order of work

All of E05 is in sprint S3. The server work comes first, because every page reads from a route.

```
F05.01 Stats APIs                              (server repo)
  T05.01.01 indexes on bookings
      │
      ├─► T05.01.02 GET /api/stats/attendee
      ├─► T05.01.03 GET /api/stats/organizer
      └─► T05.01.04 GET /api/stats/admin
              │
              ▼
F05.02 Attendee history      T05.02.01 (server) → T05.02.02 (client)
F05.03 Organizer bookings    T05.03.01 (server) → T05.03.02 (client)
F05.04 Admin lists           T05.04.01 (server) → T05.04.02 (client) → T05.04.03 (client)
              │
              ▼
F05.05 Overview pages        T05.05.01 money format + stat card
                             → T05.05.02 bar chart component
                             → T05.05.03 three Overview pages
```

**Out-of-order note:** F05.02, F05.03 and F05.04 do not depend on each other. They can be built in any order after T05.01.01. F05.05 comes last, even though the Overview page is the first thing a user sees. It reuses the money formatter, and T05.05.03 checks its numbers against the lists built in F05.02–F05.04.

**Pull requests in this epic** (branch `epic/E05-dashboards` in both repos):

| Repo | PR | Contains |
|---|---|---|
| Server | `E05 · F05.01 Stats APIs` | T05.01.01–04 and their tests |
| Server | `E05 · F05.02–04 History, organizer bookings and admin list APIs` | T05.02.01, T05.03.01, T05.04.01 and their tests |
| Client | `E05 · F05.02 Attendee booking history` | T05.02.02 |
| Client | `E05 · F05.03 Organizer bookings and check-in` | T05.03.02 |
| Client | `E05 · F05.04 Admin payments and events pages` | T05.04.02–03 |
| Client | `E05 · F05.05 Overview stats and charts` | T05.05.01–03 |

After each merge, run `git pull origin main` on `epic/E05-dashboards` before continuing (index, section 8).

---

## 8. F05.01 — Stats APIs

**Sprint:** S3

**The story:** The database knows that Tanvir bought 2 tickets for 1,000 BDT, but no route reports it. After this feature, each role has one route that returns its summary numbers. A user can call only the route for their own role.

**User story:** "As a logged-in user, I want my dashboard to show my real totals, so that I can see at a glance what I have bought, sold or earned."

**Feature goal:** `GET /api/stats/attendee`, `GET /api/stats/organizer` and `GET /api/stats/admin`, each behind `verifyToken` and its role middleware, returning numbers computed from the database.

**Done looks like:** With the running example in the database, the three routes return exactly the JSON shown in T05.01.02–04.

### T05.01.01 — Indexes on `bookings` for dashboard queries

**Goal:** Lookups of bookings by attendee, by event and by status use an index.

**Depends on:** E04 (the `bookings` table exists).

**The story:** Every dashboard query in this epic starts with "bookings of this attendee" or "bookings of these events". Without indexes, PostgreSQL reads the whole table each time.

**Technical depth:** Prisma does **not** create an index for a foreign key on PostgreSQL by itself. We add them in `schema.prisma` and create a migration named `add_booking_indexes`:

| Index | Columns | Used by |
|---|---|---|
| `bookings_attendee_id_idx` | `attendee_id` | `GET /api/stats/attendee`, `GET /api/bookings/mine` |
| `bookings_event_id_status_idx` | `event_id`, `status` | `GET /api/stats/organizer`, `GET /api/organizer/bookings` |
| `bookings_status_idx` | `status` | `GET /api/stats/admin` (group by status) |

If E04 already added any of these, this task adds only the missing ones. The `payments` table needs no new index. `booking_id` and `stripe_session_id` are already unique, and PostgreSQL backs every unique constraint with an index.

The CI workflow already runs `npx prisma migrate deploy` (since E01), and Render runs it on deploy, so no workflow change is needed.

**Output / done looks like:**

```bash
npx prisma migrate dev --name add_booking_indexes
# ... Applying migration `<timestamp>_add_booking_indexes`
psql "$DATABASE_URL" -c "\d bookings"
# Indexes:
#     "bookings_attendee_id_idx" btree (attendee_id)
#     "bookings_event_id_status_idx" btree (event_id, status)
#     "bookings_status_idx" btree (status)
```

### T05.01.02 — `GET /api/stats/attendee`

**Goal:** A logged-in attendee gets their own totals.

**Depends on:** T05.01.01.

**The story:** Tanvir's Overview page needs four numbers about his own bookings, and nobody else's.

**Technical depth:** Route chain: `verifyToken` → `verifyAttendee` → handler. Every query has `attendee_id = req.user.id`. The ID comes from the verified token, never from the URL or the body, so an attendee cannot ask for someone else's numbers.

| Field | How it is computed |
|---|---|
| `totalBookings` | Count of all the attendee's bookings, in any status |
| `ticketsBought` | Sum of `quantity` over the attendee's `PAID` and `COMPLETED` bookings (ADR-E05-2) |
| `totalSpentMinor` | Sum of `payments.amount_minor` over payments whose booking belongs to the attendee (ADR-E05-3) |
| `upcomingEvents` | Count of distinct events where the attendee has a `PAID` or `COMPLETED` booking and `events.starts_at` is later than now |
| `currency` | The server's `STRIPE_CURRENCY`, so the client knows how to format money (ADR-E05-6) |

A sum over zero rows is `null` in SQL, and Prisma returns it as `null`. The handler turns every `null` sum into `0`, so a new attendee sees `0`, not an empty card.

Example, for Tanvir after his booking:

```json
{
  "totalBookings": 1,
  "ticketsBought": 2,
  "totalSpentMinor": 100000,
  "upcomingEvents": 1,
  "currency": "bdt"
}
```

For Rima, who has no bookings in this example: every number is `0`.

**Output / done looks like:** Test `attendee stats count only PAID and COMPLETED` passes. It inserts one `PAID` booking of 2 tickets, one `PENDING` booking of 3 and one `CANCELLED` booking of 1 for the same attendee. It expects `totalBookings: 3` and `ticketsBought: 2`.

### T05.01.03 — `GET /api/stats/organizer`

**Goal:** A logged-in organizer gets totals for their own events only.

**Depends on:** T05.01.01.

**The story:** Nusrat wants to know how many tickets she has sold, how much money came in and how many seats are left, both in total and per event.

**Technical depth:** Route chain: `verifyToken` → `verifyOrganizer` → handler. Every query has the ownership filter `events.organizer_id = req.user.id`, applied as a relation filter on bookings and payments (`booking → event → organizer_id`).

| Field | How it is computed |
|---|---|
| `eventsCount` | Count of the organizer's events, past and upcoming |
| `ticketsSold` | Sum of `quantity` over `PAID` and `COMPLETED` bookings for the organizer's events |
| `revenueMinor` | Sum of `payments.amount_minor` for bookings of the organizer's events |
| `seatsRemaining` | Sum of `available_seats` over the organizer's **upcoming** events. Seats held by `PENDING` bookings are already taken out of `available_seats` (E04), so this is what can still be sold. |
| `perEvent` | One entry per event of the organizer: `{eventId, title, ticketsSold}`, sorted by `starts_at`. An event with no sales still appears, with `ticketsSold: 0`. |
| `currency` | As in T05.01.02 |

`perEvent` comes from two queries: the organizer's events (ID and title), and a `groupBy` of bookings by `event_id` with `_sum.quantity`. The handler joins them by `eventId` and fills `0` where an event has no group. Grouping bookings alone would drop events with no sales.

Example, for Nusrat after Tanvir's booking:

```json
{
  "eventsCount": 1,
  "ticketsSold": 2,
  "revenueMinor": 100000,
  "seatsRemaining": 98,
  "perEvent": [
    { "eventId": "<dhaka-tech-fest-id>", "title": "Dhaka Tech Fest 2026", "ticketsSold": 2 }
  ],
  "currency": "bdt"
}
```

**Output / done looks like:** Test `organizer stats include only own events` passes. It creates a second organizer with one event and one `PAID` booking of 5 tickets, then checks that Nusrat's `ticketsSold` is still `2` and her `perEvent` has one entry.

### T05.01.04 — `GET /api/stats/admin`

**Goal:** The admin gets platform-wide totals.

**Depends on:** T05.01.01.

**The story:** The admin wants to see the whole platform at once: who is on it, how many events and bookings there are, and how much money came in.

**Technical depth:** Route chain: `verifyToken` → `verifyAdmin` → handler. No ownership filter: the admin sees everything.

| Field | How it is computed |
|---|---|
| `usersByRole` | `groupBy` on `users.role` with a count. Every role appears, even with `0`. |
| `blockedUsers` | Count of users with `is_blocked = true` |
| `eventsCount` | Count of all events |
| `bookingsByStatus` | `groupBy` on `bookings.status` with a count. All four statuses appear, even with `0`, so the chart always has four bars. |
| `revenueMinor` | Sum of all `payments.amount_minor` |
| `currency` | As in T05.01.02 |

The handler runs the independent queries in parallel with `Promise.all`, because none of them needs another's result.

Example, with the running example only (admin, Nusrat, Tanvir and Rima registered; Tanvir's one booking):

```json
{
  "usersByRole": { "ATTENDEE": 2, "ORGANIZER": 1, "ADMIN": 1 },
  "blockedUsers": 0,
  "eventsCount": 1,
  "bookingsByStatus": { "PENDING": 0, "PAID": 1, "COMPLETED": 0, "CANCELLED": 0 },
  "revenueMinor": 100000,
  "currency": "bdt"
}
```

**Output / done looks like:** Test `admin stats fill missing statuses with 0` passes: with one `PAID` booking only, `bookingsByStatus` has all four keys.

### Acceptance criteria — F05.01

| AC ID | What must be true | How we prove it |
|---|---|---|
| AC05.01.01 | Each stats route returns real numbers computed from the database (R1.3). With the running example, the three routes return the JSON shown in T05.01.02–04. | Tests `attendee stats count only PAID and COMPLETED`, `organizer stats include only own events` and `admin stats fill missing statuses with 0` pass. A `curl` of each route on the live server after Tanvir's booking is saved to `evidence/E05/AC05.01.01/run-01/` with the commit ID and date. |
| AC05.01.02 | Each stats route is open only to its role: any other role gets `403 {"error":"Forbidden"}`, and no cookie gets `401`. | Test `stats routes reject other roles` passes: 3 routes × 2 wrong roles = 6 cases of 403, plus 3 cases of 401. Output saved to `evidence/E05/AC05.01.02/run-01/`. |
| AC05.01.03 | `PENDING` and `CANCELLED` bookings never count as sold or as revenue. | Test `attendee stats count only PAID and COMPLETED` passes, plus an organizer version of it. |
| AC05.01.04 | Revenue from `payments` equals the sum of `bookings.total_minor` for `PAID` and `COMPLETED` bookings. | A SQL query comparing the two sums on the live database returns the same value (`100000`) for both. The query and its result are saved to `evidence/E05/AC05.01.04/run-01/`. |

**Self-test:** Log in as Rima (no bookings) and call `GET /api/stats/attendee` through the browser's address bar on the client domain. Every number should be `0`, not `null`.

---

## 9. F05.02 — Attendee booking history

**Sprint:** S3

**The story:** Tanvir paid, closed the tab, and now cannot find his tickets. After this feature, "My bookings" lists all his bookings, newest first, each with the event, date, quantity, amount, booking status and payment status.

**User story:** "As an attendee, I want to see all my bookings with their payment status, so that I know which tickets are paid and which are still waiting."

**Feature goal:** `GET /api/bookings/mine` and the page `/dashboard/attendee/bookings`.

**Done looks like:** Tanvir's page shows one row: "Dhaka Tech Fest 2026", 15 January 2027, 2 tickets, BDT 1,000.00, `PAID`, "Paid".

### T05.02.01 — `GET /api/bookings/mine`

**Goal:** An attendee gets a paged list of their own bookings.

**Depends on:** T05.01.01, E04 (bookings and payments).

**The story:** The page needs one call that returns everything a row shows.

**Technical depth:** Route chain: `verifyToken` → `verifyAttendee` → `validate(query schema, 'query')` → handler.

| Query parameter | Rule | Default |
|---|---|---|
| `status` | Optional; one of `PENDING`, `PAID`, `COMPLETED`, `CANCELLED`. Anything else → 400. | All statuses |
| `page` | Whole number ≥ 1 | `1` |
| `limit` | Whole number from 1 to 50 | `10` |

The query has `attendee_id = req.user.id`, is sorted by `created_at` newest first, and includes the event's `id`, `title`, `starts_at`, `venue` and `city`, plus the payment (if any).

`paymentStatus` is derived on the server (ADR-E05-4), so the client never repeats the rule:

| Booking status | `paymentStatus` |
|---|---|
| `PENDING` | `Awaiting payment` |
| `PAID` | `Paid` |
| `COMPLETED` | `Paid` |
| `CANCELLED` | `Not paid` |

Example response for Tanvir:

```json
{
  "items": [
    {
      "id": "<booking-id>",
      "status": "PAID",
      "paymentStatus": "Paid",
      "quantity": 2,
      "unitPriceMinor": 50000,
      "totalMinor": 100000,
      "createdAt": "2026-12-24T07:10:00.000Z",
      "paidAt": "2026-12-24T07:12:30.000Z",
      "event": {
        "id": "<dhaka-tech-fest-id>",
        "title": "Dhaka Tech Fest 2026",
        "startsAt": "2027-01-15T04:00:00.000Z",
        "venue": "<venue>",
        "city": "Dhaka"
      },
      "payment": { "amountMinor": 100000, "currency": "bdt", "createdAt": "2026-12-24T07:12:30.000Z" }
    }
  ],
  "total": 1,
  "page": 1,
  "limit": 10,
  "totalPages": 1
}
```

The times and `venue` above are illustrations, not real data. The real values come from the database.

**Output / done looks like:** Test `bookings/mine returns only own bookings` passes: with bookings for Tanvir and Rima in the database, Tanvir's call returns only his. Test `bookings/mine rejects unknown status` gets `400` for `?status=REFUNDED`.

### T05.02.02 — "My bookings" page

**Goal:** `/dashboard/attendee/bookings` shows the list, with a status filter, pages, and the actions E04 allows.

**Depends on:** T05.02.01.

**The story:** The "My bookings" menu link has led to an empty page since E02. Now it shows real data.

**Technical depth:**

- The status filter and the page number live in the URL query string (`?status=PAID&page=2`), as on the events listing (E03). The back button and a reload keep the same view.
- Each row shows: event title (a link to `/events/[id]`), event date, quantity, total (formatted by T05.05.01), the booking status as a badge, and `paymentStatus`.
- Row actions use the E04 routes, and each is shown only when E04 allows it:

  | Status | Action shown | Route |
  |---|---|---|
  | `PENDING` | "Cancel" | `PATCH /api/bookings/:id/cancel` |
  | `CANCELLED` | "Remove" | `DELETE /api/bookings/:id` |
  | `PAID`, `COMPLETED` | none | — |

  Hiding a button is only for convenience. The server still checks every action (E04).

- After an action succeeds, the list is fetched again, so the page shows the server's real state.
- States: "Loading…" while fetching. "You have no bookings yet." with a link to the events listing when `total` is `0`. "Could not load your bookings. Try again." with a retry button on any error. A `403 {"error":"Account blocked"}` follows the E02 rule: log out and show the message.

**Output / done looks like:** Logged in as Tanvir, the page shows one row with `PAID` and "Paid". Logged in as Rima, it shows the empty state.

### Acceptance criteria — F05.02

| AC ID | What must be true | How we prove it |
|---|---|---|
| AC05.02.01 | An attendee sees their booking history with the payment status of each booking (R4.4). | Screenshot of Tanvir's "My bookings" page on the live site, showing `PAID` and "Paid", saved to `evidence/E05/AC05.02.01/run-01/`. |
| AC05.02.02 | An attendee never sees another attendee's bookings. | Test `bookings/mine returns only own bookings` passes. |
| AC05.02.03 | Payment status follows the table in T05.02.01 for all four booking statuses. | Test `bookings/mine derives paymentStatus` passes, with one booking in each status. |
| AC05.02.04 | The status filter and page survive a reload. | Open `?status=PAID`, reload, and the filter is still selected. Screenshot saved to `evidence/E05/AC05.02.04/run-01/`. |

**Self-test:** As Tanvir, start a new booking and close the Stripe page without paying. Your history should show a second row with `PENDING` and "Awaiting payment". After you cancel it, it shows `CANCELLED` and "Not paid", and you can remove it.

---

## 10. F05.03 — Organizer bookings and check-in

**Sprint:** S3

**The story:** On 15 January, Tanvir arrives at Dhaka Tech Fest. Nusrat needs to find his booking and mark him as arrived. E04 built the rule (`PAID → COMPLETED`, only by the event's organizer), but there is no screen. After this feature, Nusrat's "Bookings" page lists the bookings for her events, and each paid one has a "Check in" button.

**User story:** "As an organizer, I want to see the bookings for my own events and check attendees in, so that I know who is coming and who has arrived."

**Feature goal:** `GET /api/organizer/bookings` and the page `/dashboard/organizer/bookings`.

**Done looks like:** Nusrat sees Tanvir's booking, clicks "Check in", and the row shows `COMPLETED`. Another organizer sees none of Nusrat's bookings.

### T05.03.01 — `GET /api/organizer/bookings`

**Goal:** An organizer gets a paged list of bookings for their own events, and nothing else.

**Depends on:** T05.01.01.

**The story:** This is the place where a wrong query would leak data. If the ownership filter is missing, any organizer can read every attendee's name and email.

**Technical depth:** Route chain: `verifyToken` → `verifyOrganizer` → `validate(query schema, 'query')` → handler.

| Query parameter | Rule | Default |
|---|---|---|
| `eventId` | Optional UUID; a non-UUID → 400 | All the organizer's events |
| `status` | Optional; one of the four statuses | All statuses |
| `page` | Whole number ≥ 1 | `1` |
| `limit` | Whole number from 1 to 50 | `10` |

The `where` clause is always built in this order:

1. **Ownership filter first, always:** the booking's event has `organizer_id = req.user.id`.
2. Then, if given, `event_id = eventId` and `status = status`.

Because step 1 is always present, an `eventId` that belongs to another organizer matches no rows and returns an empty list (ADR-E05-7). It does not return their bookings, and it does not return 403.

Each item includes the attendee's `name` and `email`, because the organizer needs them for check-in. It never includes `password_hash`, `google_id` or `is_blocked`. The handler selects the attendee fields one by one instead of including the whole `users` row.

Example item:

```json
{
  "id": "<booking-id>",
  "status": "PAID",
  "quantity": 2,
  "totalMinor": 100000,
  "paidAt": "2026-12-24T07:12:30.000Z",
  "attendee": { "name": "Tanvir", "email": "tanvir@eventtickets.test" },
  "event": { "id": "<dhaka-tech-fest-id>", "title": "Dhaka Tech Fest 2026", "startsAt": "2027-01-15T04:00:00.000Z" }
}
```

**Output / done looks like:** Test `organizer bookings never include other organizers' events` passes. Organizer B calls `?eventId=<Nusrat's event ID>` and gets `{"items":[],"total":0,...}` with status 200. Test `organizer bookings hide private user fields` checks that no item has `passwordHash` or `googleId`.

### T05.03.02 — Organizer "Bookings" page with check-in

**Goal:** `/dashboard/organizer/bookings` lists the bookings, filters them by event and status, and checks attendees in.

**Depends on:** T05.03.01, E04 (`PATCH /api/bookings/:id/complete`).

**The story:** Nusrat picks "Dhaka Tech Fest 2026" in the event filter and finds Tanvir's row.

**Technical depth:**

- The event filter is a dropdown filled from `GET /api/organizer/events` (E03), so it lists only Nusrat's own events.
- `eventId`, `status` and `page` live in the URL query string. "My events" (E03) links to this page with `?eventId=<id>`, so each event card can open its own bookings.
- "Check in" appears only on `PAID` rows. It calls `PATCH /api/bookings/:id/complete`, then fetches the list again. If the server answers `409` (for example, the booking is no longer `PAID` because it was already checked in from another tab), the page shows the server's message and refreshes the list.
- States: loading, empty ("No bookings for this event yet."), error with retry, as in T05.02.02.

**Output / done looks like:** Nusrat checks Tanvir in. His row changes from `PAID` to `COMPLETED`. On Tanvir's own history page, the status is `COMPLETED` and the payment status is still "Paid".

### Acceptance criteria — F05.03

| AC ID | What must be true | How we prove it |
|---|---|---|
| AC05.03.01 | An organizer sees only bookings for their own events, even when they pass another organizer's `eventId`. | Test `organizer bookings never include other organizers' events` passes. A live `curl` as organizer B with Nusrat's event ID returns an empty list; saved to `evidence/E05/AC05.03.01/run-01/`. |
| AC05.03.02 | The organizer list never exposes private user fields. | Test `organizer bookings hide private user fields` passes. |
| AC05.03.03 | Check-in moves a `PAID` booking to `COMPLETED` from this page, and "Tickets sold" stays the same after it (ADR-E05-2). | Screenshots before and after check-in, plus `GET /api/stats/organizer` still returning `ticketsSold: 2`, saved to `evidence/E05/AC05.03.03/run-01/`. |

**Self-test:** As Nusrat, change the URL to `?eventId=` plus a random UUID. You should see the empty state, not an error and not anyone else's data.

---

## 11. F05.04 — Admin payments and events pages

**Sprint:** S3

**The story:** The admin's menu has had "Payments" and "Events" since E02, but both pages are empty. After this feature, "Payments" lists every verified payment on the platform, newest first. "Events" lists every event, with a delete button that uses E03's rules.

**User story:** "As the admin, I want to see every payment and every event, so that I can check the platform's money and remove events that should not be there."

**Feature goal:** `GET /api/admin/payments`, `GET /api/admin/events`, and the pages `/dashboard/admin/payments` and `/dashboard/admin/events`.

**Done looks like:** The Payments page shows one row: Tanvir's email, "Dhaka Tech Fest 2026", BDT 1,000.00, the payment date and the Stripe session ID.

### T05.04.01 — `GET /api/admin/payments` and `GET /api/admin/events`

**Goal:** The admin gets paged lists of all payments and all events.

**Depends on:** T05.01.01.

**The story:** The admin needs evidence of every payment the server verified. That is exactly what the `payments` table holds.

**Technical depth:** Both routes: `verifyToken` → `verifyAdmin` → `validate(query schema, 'query')` → handler. Both take `page` (default `1`) and `limit` (default `10`, maximum `50`) and answer `{items, total, page, limit, totalPages}`.

`GET /api/admin/payments` reads `payments`, newest first, and includes the booking's attendee email and the event title. Example item:

```json
{
  "id": "<payment-id>",
  "amountMinor": 100000,
  "currency": "bdt",
  "createdAt": "2026-12-24T07:12:30.000Z",
  "stripeSessionId": "cs_test_<...>",
  "attendeeEmail": "tanvir@eventtickets.test",
  "eventTitle": "Dhaka Tech Fest 2026",
  "bookingId": "<booking-id>"
}
```

The Stripe session ID lets the admin find the same payment in Stripe's test dashboard. It is not a secret: it cannot be used to move money without the secret key.

`GET /api/admin/events` reads all events, past and upcoming, sorted by `starts_at`. Each item has `id`, `title`, `category`, `city`, `startsAt`, `totalSeats`, `availableSeats`, `priceMinor`, and the organizer's `name` and `email`.

Deleting an event uses the existing `DELETE /api/events/:id` (E03). It already allows the admin, and it already answers `409` when the event has `PENDING`, `PAID` or `COMPLETED` bookings (made real in E04). No new delete route is added.

**Output / done looks like:** Test `admin payments lists all payments` passes. It inserts payments for two attendees and two organizers' events, and expects both in the list. Test `admin lists reject non-admins` gets `403` for Nusrat and Tanvir on both routes.

### T05.04.02 — Admin "Payments" page

**Goal:** `/dashboard/admin/payments` shows the payments table with pages.

**Depends on:** T05.04.01, T05.05.01 (money formatting).

**The story:** The admin opens Payments and sees Tanvir's 1,000 BDT.

**Technical depth:** Columns: date, attendee email, event title, amount (formatted with the row's own `currency`), Stripe session ID (shortened on screen, with the full value in a `title` tooltip). `page` lives in the URL. States: loading, empty ("No payments yet."), error with retry.

**Output / done looks like:** The page shows one row with "BDT 1,000.00" and Tanvir's email.

### T05.04.03 — Admin "Events" page

**Goal:** `/dashboard/admin/events` lists all events and lets the admin delete one.

**Depends on:** T05.04.01.

**The story:** An event that breaks the rules must be removable by the admin, not only by its organizer.

**Technical depth:** Columns: title, organizer, city, date, seats (`availableSeats / totalSeats`), price. "Delete" asks for confirmation first ("Delete 'Dhaka Tech Fest 2026'? This cannot be undone."), then calls `DELETE /api/events/:id`. A `409` answer is shown as the server's message. For "Dhaka Tech Fest 2026", Tanvir's `PAID` booking blocks the delete, so the admin sees the 409 message and the event stays.

**Output / done looks like:** Deleting an event with no bookings removes its row. Deleting "Dhaka Tech Fest 2026" shows the 409 message.

### Acceptance criteria — F05.04

| AC ID | What must be true | How we prove it |
|---|---|---|
| AC05.04.01 | The admin sees all payments in the dashboard (R4.4). | Screenshot of the live Payments page showing Tanvir's payment, saved to `evidence/E05/AC05.04.01/run-01/`. Test `admin payments lists all payments` passes. |
| AC05.04.02 | Only the admin can call `GET /api/admin/payments` and `GET /api/admin/events`. | Test `admin lists reject non-admins` passes (4 cases of 403). |
| AC05.04.03 | The admin can delete an event without bookings, and cannot delete one that has bookings. | Screenshots of both cases saved to `evidence/E05/AC05.04.03/run-01/`. |

**Self-test:** Compare the admin Payments page with Stripe's test dashboard. Every row should have a matching payment there, with the same session ID and amount.

---

## 12. F05.05 — Overview pages with stat cards and one chart

**Sprint:** S3

**The story:** Every Overview page still shows E02's placeholder dashes. After this feature, each one shows real stat cards from F05.01. The organizer and admin pages also show a bar chart. This is the "stats overview" the brief asks for (R1.3).

**User story:** "As a logged-in user, I want my dashboard's first page to summarise my activity in numbers and a chart, so that I understand my situation without opening every list."

**Feature goal:** A shared money formatter and stat card, one bar chart component, and the three Overview pages filled with real data.

**Done looks like:** The numbers on each Overview page match the API and the lists from F05.02–F05.04.

### T05.05.01 — Money formatter and stat card

**Goal:** One function formats money everywhere, and one component shows a labelled number.

**Depends on:** F05.01 (responses carry `currency`).

**The story:** Money appears on four pages in this epic. If each page formatted it its own way, one would sooner or later show `100000` instead of "BDT 1,000.00".

**Technical depth:**

- `src/lib/formatMoney.js` takes `amountMinor` and `currency`. It divides by 100 and formats with `Intl.NumberFormat` (style `currency`, upper-cased currency code). It is the only place in the client that divides by 100. BDT and USD both use 2 decimal places. A currency without minor units would need a different divisor, which is out of scope.
- `src/components/StatCard.js` takes a `label` and a `value` (already formatted). While the value is not loaded yet, it shows a grey block of the same size, so the layout does not jump when the number arrives.

**Output / done looks like:** `formatMoney(100000, "bdt")` returns a string containing `1,000.00`. The exact currency symbol or code depends on the browser's locale data and is **to be verified**.

### T05.05.02 — Bar chart component

**Goal:** One client component draws a bar chart from a list of `{label, value}` pairs.

**Depends on:** T05.05.01.

**The story:** The organizer and the admin each need one chart with the same shape: names on one axis, counts on the other.

**Technical depth:** `src/components/charts/BarChartCard.js` is a client component (`"use client"`), because Recharts needs the browser. It wraps Recharts' `ResponsiveContainer`, `BarChart`, `XAxis`, `YAxis`, `Tooltip` and `Bar`. `ResponsiveContainer` takes its size from its parent, so the parent must have a fixed height (proposed: 280 px). Without a height the chart renders at 0 px and looks missing. The Y axis shows only whole numbers (`allowDecimals` off), because tickets and bookings are counted in whole units. With an empty list, the component shows "No data yet." instead of an empty frame.

| Used on | Data | Example with the running example |
|---|---|---|
| Organizer Overview | `perEvent`: label = `title`, value = `ticketsSold` | One bar: "Dhaka Tech Fest 2026" = 2 |
| Admin Overview | `bookingsByStatus`: label = status, value = count | Four bars: PENDING 0, PAID 1, COMPLETED 0, CANCELLED 0 |

**Output / done looks like:** Both charts render on a desktop screen, and hovering a bar shows its label and value.

### T05.05.03 — The three Overview pages

**Goal:** `/dashboard/attendee`, `/dashboard/organizer` and `/dashboard/admin` show real stat cards, and the last two show a chart.

**Depends on:** T05.05.01, T05.05.02, F05.01.

**The story:** The placeholder dashes from E02 are replaced.

**Technical depth:** Each page calls its own stats route once on load and shows:

| Page | Stat cards | Chart |
|---|---|---|
| Attendee | Total bookings · Tickets bought · Total spent · Upcoming events | none (cards are the stats overview) |
| Organizer | My events · Tickets sold · Revenue · Seats remaining | Tickets sold per event |
| Admin | Attendees · Organizers · Blocked users · Events · Revenue | Bookings by status |

With the running example, the cards read:

- Tanvir: 1 · 2 · BDT 1,000.00 · 1
- Nusrat: 1 · 2 · BDT 1,000.00 · 98
- Admin: 2 · 1 · 0 · 1 · BDT 1,000.00

Each card links to the matching list where one exists ("Tickets sold" → `/dashboard/organizer/bookings`, "Revenue" on the admin page → `/dashboard/admin/payments`). From there the user can check the number.

States: while loading, the cards show their grey blocks (T05.05.01). On error, one message replaces the cards: "Could not load your stats. Try again." with a retry button.

**Output / done looks like:** On the live site, each Overview page shows the numbers listed above for the running example.

### Acceptance criteria — F05.05

| AC ID | What must be true | How we prove it |
|---|---|---|
| AC05.05.01 | Each role's dashboard shows a stats overview with real data from the database, and the organizer and admin pages show a chart (R1.3). | Screenshots of the three live Overview pages, plus the matching stats API responses, saved to `evidence/E05/AC05.05.01/run-01/` with the commit ID and date. |
| AC05.05.02 | The numbers on each Overview page match the lists. Nusrat's "Tickets sold" equals the sum of quantities of `PAID` and `COMPLETED` rows on her Bookings page. The admin's "Revenue" equals the sum of amounts on the Payments page. | Side-by-side screenshots saved to `evidence/E05/AC05.05.02/run-01/`. |
| AC05.05.03 | No placeholder dashes from E02 remain on any Overview page. | `grep -rn "—" src/app/dashboard/*/page.js` (or whatever placeholder text E02 used) finds no placeholder card values; output saved to `evidence/E05/AC05.05.03/run-01/`. |

**Self-test:** As Tanvir, book and pay for 1 more ticket. Then reload each Overview page. Tanvir should show 3 tickets bought, Nusrat 3 tickets sold and 97 seats remaining, and the admin 2 payments on the Payments page.

---

## 13. Epic exit checklist

- [ ] All ACs from AC05.01.01 to AC05.05.03 pass, with evidence saved
- [ ] ADR-E05-1 to ADR-E05-7 written in `docs/adr/`
- [ ] CI green on `main` in both repos
- [ ] READMEs list the new dashboard pages and the stats routes
- [ ] Placeholders in section 5 are still accurate
- [ ] Demo works on the live site: Tanvir's history, Nusrat's check-in, the admin's payments, and three Overview pages with real numbers
- [ ] `epic/E05-dashboards` deleted in both repos, after its last PR merges

---

## 14. What the next epic picks up

After E05, every mandatory feature in the brief exists. But the app has only been checked on a desktop screen, each page invents its own loading and error text, and the database holds only the running example. A reviewer opening the live site on a phone, or seeing a nearly empty chart, would not see a finished product. The READMEs also do not yet cover the brief's required items.

**E06 — [E06-polish-and-submission.md](E06-polish-and-submission.md)** fixes this. It adds:

- a responsive check of every page at 375, 768 and 1280 px, including the tables built here;
- shared loading, empty and error states across the whole app, including `app/loading.js`, `app/error.js` and `app/not-found.js`;
- a reload test of every private route on the live site (R5.2);
- a demo seed with the admin, Nusrat, Tanvir, Rima and 6–9 events, so the charts and lists have real variety;
- the final READMEs, with test logins per role and the design decision (the seat hold);
- the final requirement-ID check and submission checklist.

What E06 reuses from E05:

- `StatCard`, `BarChartCard` and `formatMoney`, which the polish work restyles but keeps;
- the simple loading, empty and error states, which it replaces with the shared versions;
- the three stats routes and four list routes, whose example responses go into the server README;
- the booking indexes from T05.01.01.
