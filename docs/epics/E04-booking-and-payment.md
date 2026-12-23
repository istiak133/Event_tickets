# E04 — Booking and Stripe Payment

| Field | Value |
|---|---|
| Epic ID | E04 |
| Owner | Mostly `istiak133/Event_tickets-server`; F04.06 is in `istiak133/Event_tickets` (client) |
| Depends on | E00 (CI, deploy, rewrite), E01 (`verifyToken`, `verifyRole`, `validate`), E02 (role dashboards), E03 (`events` table, details page) |
| Sprint | S2 (24 December 2026, morning, second half) |
| Features | F04.01 Bookings and payments tables · F04.02 Seat hold and booking creation · F04.03 Stripe Checkout session · F04.04 Server-side payment verification · F04.05 Status changes and hold expiry · F04.06 Client checkout flow |
| Release gate | E05 does not start until the rush-case test (AC04.02.02) and the idempotency test (AC04.04.03) pass in CI, and one live test-card payment (AC04.06.03) succeeds. |
| Brief items | R3.1 (bookings part), R4.1, R4.2, R4.3 |
| Source documents | `_Web Instructor Trainee.pdf`, `epic-writing-rules.md`, [README.md](README.md) (the epic index), [E03-events-crud-and-listing.md](E03-events-crud-and-listing.md) |

---

## 1. The story so far

Nusrat is an organizer. Since E03 she has published "Dhaka Tech Fest 2026": category `TECH`, held in Dhaka on 15 January 2027, 100 seats, 500 BDT per ticket. Anyone can find it on the home page by searching, filtering, sorting and paging, and can open its details page at `/events/<id>`. That page shows "100 seats left" and a **Book tickets** button.

What earlier epics already built:

- **E00:** Two repos with protected `main` branches and green CI. The browser talks only to `/api/*` on the client's domain, and a Next.js rewrite forwards those calls to the Express server. Both apps are live on Vercel and Render, with PostgreSQL on Neon.
- **E01:** Registration, login and Google login. The server issues a JWT in an httpOnly cookie named `token`. The middleware is in place: `verifyToken` (reads the user's role and block status fresh from the database), `verifyRole`, `verifyAttendee`, `verifyOrganizer`, `verifyAdmin`, and `validate(schema, source)` with Zod.
- **E02:** Each role lands on its own dashboard. The admin can list users, change a role and block a user.
- **E03:** The `events` table, with the database rule `CHECK (available_seats >= 0 AND available_seats <= total_seats)`. Organizers can create, edit and delete their own events. The listing has server-side search, filter, sort and pagination.

What is still broken for the user:

- Tanvir wants 2 tickets. He clicks **Book tickets**, and nothing happens, because the button is a disabled placeholder (E03, section 5).
- There is no `bookings` table, so no booking can be saved.
- There is no payment, so Nusrat cannot earn anything.
- E03's rule "an event with bookings cannot be deleted" cannot be checked, because no bookings exist yet.

---

## 2. What this epic is about

### The problem

Selling tickets online has two hard parts.

The first is **seats**. "Dhaka Tech Fest 2026" has 100 seats. Near the end, 3 are left, and Tanvir and Rima each try to book 2 at the same moment. If the server reads "3 left" for both of them before either one writes, both bookings succeed. Then 4 tickets have been sold for 3 seats. The brief asks for at least one business rule enforced on the server (R4.3). Ours is: **the server never sells more seats than exist, even when requests arrive at the same moment.**

The second is **money**. The brief says payment must be "verified on the server before the booking is confirmed" (R4.2). The browser cannot be trusted. Anyone can open the browser's developer tools and send `{"status":"PAID"}`, or change the price before it reaches the server. So the server must ask Stripe itself whether the money arrived, how much arrived, and for which booking. It must do this safely when Stripe tells it twice, or when the attendee reloads the success page five times.

### Why now

Booking needs four things that already exist:

- events with seats and a price (E03);
- a logged-in attendee whose role the server trusts (E01);
- a details page to start from (E03);
- a live server Stripe can reach (E00).

E05 (dashboards and history) needs bookings and payments to count and list. So E04 sits exactly between them.

### What we will solve

1. Add the `bookings` and `payments` tables.
2. Hold seats when a booking is created, with one atomic SQL statement, so overselling is impossible (R4.3).
3. Create a Stripe Checkout session for the booking and send the attendee to Stripe's payment page (R4.1).
4. Verify each payment on the server, through both a confirm endpoint and a Stripe webhook, using one function that is safe to run any number of times (R4.2).
5. Move a booking through its statuses, with the right role making each change: cancel, check-in (complete), delete, and automatic expiry of unpaid holds (R4.3).
6. Give bookings full create, read, update and delete (R3.1, bookings part).
7. Build the client flow: details page → quantity → Stripe → success page (R4.1).
8. Turn on E03's delete guard: an event with active bookings cannot be deleted.

### What we will NOT do

| Not in E04 | Done in |
|---|---|
| The attendee's booking history list (`GET /api/bookings/mine`) | E05 — [E05-dashboards-and-history.md](E05-dashboards-and-history.md) |
| The organizer's bookings list and check-in page | E05 — [E05-dashboards-and-history.md](E05-dashboards-and-history.md) (E04 only builds the `complete` API) |
| Admin's "all payments" page and every stat card or chart | E05 — [E05-dashboards-and-history.md](E05-dashboards-and-history.md) |
| Responsive polish, skeleton loaders, final README | E06 — [E06-polish-and-submission.md](E06-polish-and-submission.md) |
| Refunds, cancelling a PAID booking, partial refunds | Out of scope for the whole project |
| PDF ticket download, email receipt | Optional bonus, only if E06 finishes early |

---

## 3. Epic goal and what "done" looks like

**Goal:** An attendee can book tickets for an upcoming event, pay with Stripe in test mode, and see the booking confirmed only after the server has verified the payment with Stripe. Available seats can never go below zero or be sold twice, however many requests arrive at once.

**Done looks like:**

1. Tanvir opens "Dhaka Tech Fest 2026", picks 2 tickets and pays with the test card `4242 4242 4242 4242`. He lands on `/bookings/<id>/success`, which shows `Status: PAID · Total: 1,000 BDT`. The details page now says `98 seats left`.
2. In the database, `SELECT status, quantity, total_minor FROM bookings WHERE id = '<id>';` returns `PAID | 2 | 100000`, and `payments` has exactly one row for that booking.
3. `npm test` in the server repo passes the rush-case test: with 3 seats left, two parallel requests for 2 seats each give exactly one `201` and one `409`, and `available_seats` ends at `1`.
4. `npm test` passes the 50-parallel-requests test: on a 10-seat event, exactly 10 bookings succeed, 40 get `409`, and `available_seats` ends at `0`.
5. Sending the same `checkout.session.completed` event to the webhook twice, and calling the confirm endpoint three times, still leaves exactly **one** `payments` row.
6. A `POST /api/bookings/<id>/confirm` for a session that is not paid returns `402`, and the booking stays `PENDING`.
7. Cancelling a `PENDING` booking of 2 tickets returns its 2 seats: `available_seats` goes from 98 back to 100.

---

## 4. Before you start, learn these

Each concept below only uses ideas from the rows above it.

| Concept | Plain meaning | Needed by |
|---|---|---|
| Minor units | Money stored as a whole number of the smallest unit: 500 BDT is stored as `50000` (poisha). Whole numbers never have rounding errors; numbers like `0.1 + 0.2` do. Stripe also uses minor units. | T04.01.01 |
| Price snapshot | Copying the ticket price into the booking when it is created (`unit_price_minor`). If Nusrat changes the price later, Tanvir's booking still shows what he agreed to pay. | T04.01.01 |
| Foreign key | A column that must hold the `id` of a row in another table, for example `bookings.event_id` → `events.id`. The database refuses a booking for an event that does not exist. | T04.01.01 |
| Unique constraint | A database rule that no two rows may have the same value in a column. `payments.stripe_session_id` is unique, so one Stripe payment can never be recorded twice. | T04.01.02 |
| Transaction | A group of SQL statements that either all succeed or all fail together. If anything inside fails, the database undoes the whole group (rollback). | T04.02.02 |
| Race condition | A bug that appears only when two requests run at the same time and their steps interleave in an unlucky order. | T04.02.02 |
| Read-then-write | Reading a value in one step ("3 seats left"), deciding in the code, then writing in a second step. Between the two steps another request can change the value, which causes a race condition. | T04.02.02 |
| Row lock | When PostgreSQL updates a row, it locks that row until the transaction ends. A second transaction that wants to update the same row waits. | T04.02.02 |
| Conditional (atomic) update | One `UPDATE … WHERE <condition>` statement that checks and changes a row in a single step while holding the row lock. It reports how many rows it changed; `0` means the condition was false. | T04.02.02 |
| Seat hold | Taking seats out of `available_seats` as soon as a booking is created, before payment, and giving them back if the booking is cancelled or expires. | T04.02.02 |
| Concurrency test | A test that sends many requests at the same time (in parallel) and checks that the final state is still correct. | T04.02.03 |
| Payment gateway | A service that takes card payments for us and tells us the result. We use Stripe in test mode: no real money moves, and test cards such as `4242 4242 4242 4242` always succeed. | T04.03.01 |
| Stripe Checkout session | An object we create on Stripe's server for one purchase. Stripe returns a `url` to a payment page that Stripe hosts. The attendee pays there, and Stripe redirects them back to our `success_url`. | T04.03.03 |
| Secret key vs publishable key | Stripe's secret key (`sk_test_…`) can create sessions and read payments, so it lives only on our server. The publishable key (`pk_test_…`) is safe in a browser. With hosted Checkout we do not need it. | T04.03.01 |
| Compensation | Undoing an earlier committed step when a later step fails. Here: seats were held, then Stripe failed, so we cancel the booking and give the seats back. | T04.03.04 |
| Idempotent | An operation that has the same result whether it runs once or ten times. "Mark booking 001 as paid" must be idempotent, because Stripe and the browser may both ask for it, more than once. | T04.04.01 |
| Webhook | An HTTP request that another service (Stripe) sends to **our** server when something happens, for example `checkout.session.completed`. We do not call it; Stripe calls us. | T04.04.03 |
| Webhook signature | Stripe signs every webhook body with a shared secret (`whsec_…`) and puts the signature in the `Stripe-Signature` header. Our server recomputes it over the exact raw bytes of the body. A request with a wrong signature did not come from Stripe and is rejected. | T04.04.03 |
| Raw body | The request body exactly as the bytes arrived, before any JSON parsing. Parsing and re-printing JSON can change spaces or key order, and then the signature no longer matches. | T04.04.03 |
| Replay | Sending a valid old message again (for example a real paid session ID) to get something for free, such as confirming a different booking with it. | T04.04.01 |
| Hold expiry and lazy sweep | A hold ends at `expires_at`. The Stripe `checkout.session.expired` webhook cancels expired holds. A lazy sweep is a clean-up that runs at a convenient moment (here: just before a new booking), instead of a timer, and catches holds the webhook missed. | T04.05.04 |
| Mock | A fake version of a module used only in tests. Our tests replace the Stripe module with a mock, so tests never call Stripe over the internet and always behave the same way. | T04.02.03 |

---

## 5. What is real and what is a placeholder

| Part | What it is in E04 | Becomes real in |
|---|---|---|
| Stripe in automated tests | `src/services/stripe.service.js` is replaced by a mock in Vitest. Real Stripe is used only in manual and live tests (AC04.06.03). | Stays a mock in tests on purpose (ADR-E04-5) |
| Stripe mode | Test mode keys (`sk_test_…`). No real money. | Stays test mode; the brief asks for sandbox |
| Currency | `STRIPE_CURRENCY=bdt`, **to be verified**. If Stripe test mode rejects `bdt`, switch to `usd` everywhere (5 USD per ticket), as the index says. | Decided in T04.03.01 |
| Attendee booking history | Only `GET /api/bookings/:id` (one booking) and the success page | E05 (`GET /api/bookings/mine`, history page) |
| Organizer check-in | API only: `PATCH /api/bookings/:id/complete`, tested with Supertest | E05 (organizer bookings page with a check-in button) |
| Admin payments view | Rows exist in `payments`, but there is no page | E05 (`GET /api/admin/payments`) |
| Success page design | Plain text with status, total and a link to the dashboard | E06 (styled, responsive, with loading skeleton) |
| Vercel preview deployments | Previews point at the production server and the same Stripe test account | Accepted as is: test mode only (see T04.04.04) |
| E03 delete guard ("409 if the event has bookings") | Becomes real in this epic (T04.05.06) | — |
| The disabled **Book tickets** button from E03 | Becomes real in this epic (T04.06.01) | — |

---

## 6. Decisions to make (ADRs)

Every choice below is **proposed, decided in an ADR** in `docs/adr/` during this epic.

| ADR ID | Decision | Proposed choice | Main alternative | Why |
|---|---|---|---|---|
| ADR-E04-1 | When do seats go down? | **Hold at booking creation** with one conditional `UPDATE`. Release on cancel or expiry. | Decrement only after the payment is verified | With decrement-after-payment, Tanvir and Rima can both reach Stripe for the last 2 seats, and both pay. One of them then has paid for a seat that does not exist, and needs a refund we cannot issue. With a hold, the second person is stopped with `409` **before** paying. The cost: unpaid holds block seats for up to 30 minutes, which expiry (T04.05.04) handles. |
| ADR-E04-2 | How does the server learn a payment succeeded? | **Both**: a confirm endpoint called by the success page, and the Stripe webhook. Both call the same idempotent `markBookingPaid`. | Webhook only | Webhook alone is the most reliable, but it can arrive seconds after the attendee lands on the success page, and the page would show "PENDING". The confirm endpoint gives an instant answer. The webhook covers the case where the attendee closes the tab before the success page loads. Because both run the same idempotent function, running both is safe. |
| ADR-E04-3 | Which statuses exist? | `PENDING`, `PAID`, `COMPLETED`, `CANCELLED`. **No `APPROVED`.** | Add `APPROVED` (organizer approves each paid booking) | For tickets, the server's payment verification is the approval: seats are already held and the price is fixed. A manual approval step would make Tanvir wait for Nusrat for no reason. The brief lists statuses as examples ("such as"). The organizer still has a role in the flow: check-in (`PAID → COMPLETED`). |
| ADR-E04-4 | Which Stripe product? | **Stripe Checkout** (hosted payment page) | Payment Intents with Stripe Elements (card form inside our page) | With Checkout, card details never touch our pages, there is no card form to build, and Stripe handles test cards and 3-D Secure. Elements gives a custom look but needs more client code and more to explain. That time is better spent on E05 and E06. |
| ADR-E04-5 | Stripe in automated tests | **Mock** `stripe.service.js` in Vitest | Call real Stripe test mode from CI | CI must not depend on the internet or on Stripe being up, and it must not hold the secret key. A mock gives the same answer every run and lets us fake cases that are hard to produce for real ("paid, but the amount is wrong"). Real Stripe is still tested by hand and on the live site. |
| ADR-E04-6 | Hold length | **30 minutes**, the same value for `bookings.expires_at` and the Stripe session's `expires_at` | 10 or 15 minutes | Stripe's minimum session expiry is said to be 30 minutes (**to be verified**). If our hold were shorter than the Stripe session, an attendee could pay after we had released the seats. Using the same value for both keeps them aligned. |

---

## 7. Order of work

All of E04 is in sprint S2. The work runs in this order:

```
F04.01 Tables (server)
  T04.01.01 bookings ─► T04.01.02 payments
      │
      ▼
F04.02 Seat hold (server)
  T04.02.01 route + validation ─► T04.02.02 hold transaction ─► T04.02.03 concurrency tests
      │
      ▼
F04.03 Stripe Checkout (server)
  T04.03.01 account + keys ─► T04.03.02 stripe.service ─► T04.03.03 create session ─► T04.03.04 compensation
      │
      ▼
F04.04 Verification (server)
  T04.04.01 markBookingPaid ─┬─► T04.04.02 confirm endpoint
                             └─► T04.04.03 webhook ─► T04.04.04 stripe listen + live endpoint
                                          │
                                          ▼
                             T04.04.05 idempotency tests
      │
      ▼
F04.05 Status changes (server)
  T04.05.05 GET one booking ─► T04.05.01 cancel ─► T04.05.04 expiry
                              T04.05.02 complete
                              T04.05.03 delete
                              T04.05.06 event delete guard
      │
      ▼
F04.06 Client flow (client)
  T04.06.01 book button ─► T04.06.02 redirect ─► T04.06.03 success page ─► T04.06.04 cancelled message ─► T04.06.05 live test
```

**Out-of-order notes:**

- **T04.05.05 (read one booking) comes before T04.05.01 (cancel).** Cancel, complete and delete all load the booking and check who may touch it. T04.05.05 builds that load-and-check step first.
- **T04.05.04 (expiry) comes after T04.05.01 (cancel).** Expiry reuses cancel's "status → `CANCELLED` and give seats back" step.
- **T04.03.01 (Stripe account) can be started at the very beginning of the sprint**, in parallel with F04.01. Signing up and checking whether `bdt` works may take time, and it decides the running example's currency.

**Pull requests in this epic** (branch `epic/E04-booking-payment` in both repos):

| Repo | PR | Contains |
|---|---|---|
| Server | `E04 · F04.01 Bookings and payments tables` | T04.01.01–02 |
| Server | `E04 · F04.02 Seat hold and booking creation` | T04.02.01–03 |
| Server | `E04 · F04.03 Stripe Checkout session` | T04.03.01–04 |
| Server | `E04 · F04.04 Server-side payment verification` | T04.04.01–05 |
| Server | `E04 · F04.05 Status changes and hold expiry` | T04.05.01–06 |
| Client | `E04 · F04.06 Checkout flow` | T04.06.01–05 |

---

## 8. F04.01 — Bookings and payments tables

**Sprint:** S2

**The story:** Today Tanvir's wish to buy 2 tickets has nowhere to be stored. After this feature, the database has a `bookings` table that remembers who booked what, how many, at what price and in which status. It also has a `payments` table that holds one row per payment Stripe has confirmed.

**User story:** "As an attendee, I want my booking and payment saved, so that my tickets still exist after I close the browser."

**Feature goal:** Two new tables and their migration, with rules in the database that make bad data impossible.

**Done looks like:** `npx prisma migrate deploy` creates both tables locally and in CI, and `\d bookings` in `psql` shows every column and constraint listed below.

### T04.01.01 — `bookings` table

**Goal:** The `Booking` model and the `BookingStatus` enum exist, and a migration creates the `bookings` table.

**Depends on:** E03 (`events` table), E01 (`users` table).

**The story:** A booking links one attendee (Tanvir) to one event ("Dhaka Tech Fest 2026") with a quantity (2) and a price.

**Technical depth:** The Prisma model `Booking` maps to table `bookings` with `@@map`. Columns use snake_case through `@map`.

| Column | Type | Rule | Why |
|---|---|---|---|
| `id` | uuid, primary key | generated | Random IDs cannot be guessed by counting (001, 002…). |
| `event_id` | uuid | foreign key → `events.id` | A booking must belong to a real event. |
| `attendee_id` | uuid | foreign key → `users.id` | A booking must belong to a real user. |
| `quantity` | int | 1–10 (checked by Zod; see T04.02.01) | Business rule: at most 10 tickets per booking. |
| `unit_price_minor` | int | copied from `events.price_minor` at creation | Price snapshot: a later price change does not alter this booking. |
| `total_minor` | int | `quantity × unit_price_minor`, computed on the server | The amount Stripe must charge. Never taken from the client. |
| `status` | `BookingStatus` | default `PENDING` | See the state table in F04.05. |
| `stripe_session_id` | text, nullable, **unique** | set after the Stripe session is created | Links the booking to exactly one Stripe session. It is null for a moment between booking insert and session creation. |
| `expires_at` | timestamptz | `created_at + 30 minutes` | The end of the seat hold (ADR-E04-6). |
| `paid_at` | timestamptz, nullable | set when the status becomes `PAID` | Shown in history (E05). |
| `completed_at` | timestamptz, nullable | set when the status becomes `COMPLETED` | Check-in time. |
| `cancelled_at` | timestamptz, nullable | set when the status becomes `CANCELLED` | Shows when the seats came back. |
| `created_at`, `updated_at` | timestamptz | automatic | Sorting and audit. |

Enum `BookingStatus` = `PENDING | PAID | COMPLETED | CANCELLED` (ADR-E04-3).

Indexes: `(attendee_id)` for "my bookings" (E05), `(event_id, status)` for organizer lists and the delete guard, and `(status, expires_at)` for the lazy sweep.

For Tanvir's booking, the row will be:

| event_id | attendee_id | quantity | unit_price_minor | total_minor | status |
|---|---|---|---|---|---|
| Dhaka Tech Fest 2026 | Tanvir | 2 | 50000 | 100000 | PENDING |

**Output / done looks like:**

```bash
npx prisma migrate dev --name add_bookings
psql "$DATABASE_URL" -c '\d bookings'
# ... status | "BookingStatus" | not null | 'PENDING'::"BookingStatus"
# Indexes: "bookings_stripe_session_id_key" UNIQUE ...
```

### T04.01.02 — `payments` table

**Goal:** The `Payment` model exists, and a migration creates the `payments` table.

**Depends on:** T04.01.01.

**The story:** When Stripe confirms Tanvir's 1,000 BDT, we need a record of **that payment** that is separate from the booking. The admin's "all payments" page (E05) reads this table.

**Technical depth:**

| Column | Type | Rule | Why |
|---|---|---|---|
| `id` | uuid, primary key | generated | — |
| `booking_id` | uuid, **unique** | foreign key → `bookings.id` | One booking has at most one payment. A second insert for the same booking fails. |
| `stripe_session_id` | text, **unique** | from the verified session | One Stripe session is recorded at most once. This is the database-level guard behind idempotency (T04.04.01). |
| `stripe_payment_intent_id` | text | from the verified session | The ID to search for in the Stripe dashboard. |
| `amount_minor` | int | the amount Stripe reports, after it was checked against `total_minor` | What was really charged. |
| `currency` | text | for example `bdt` | Stored as Stripe reports it. |
| `created_at` | timestamptz | automatic | Payment time for reports. |

A row is written **only** for a payment the server has verified. There is no "failed payment" row. Failed or abandoned payments leave the booking `PENDING` until it expires.

**Output / done looks like:** `psql "$DATABASE_URL" -c '\d payments'` shows both unique indexes, `payments_booking_id_key` and `payments_stripe_session_id_key`.

### Acceptance criteria — F04.01

| AC ID | What must be true | How we prove it |
|---|---|---|
| AC04.01.01 | The `bookings` and `payments` tables exist with the columns, foreign keys and unique constraints above (R3.1, bookings part). | `\d bookings` and `\d payments` output saved to `evidence/E04/AC04.01.01/run-01/` with the commit ID and date. |
| AC04.01.02 | A second payment row with the same `stripe_session_id` is refused by the database. | In `psql`, insert a payment twice with the same session ID. The second insert fails with `duplicate key value violates unique constraint "payments_stripe_session_id_key"`. Output saved to `evidence/E04/AC04.01.02/run-01/`. |
| AC04.01.03 | CI runs the new migrations before the tests, and the check stays green. | `server-ci` run link and screenshot saved to `evidence/E04/AC04.01.03/run-01/`. |

**Self-test:** In `psql`, try to insert a booking with an `event_id` that does not exist, and check that the foreign key refuses it.

---

## 9. F04.02 — Seat hold and booking creation

**Sprint:** S2

**The story:** Today **Book tickets** has nothing to call. After this feature, `POST /api/bookings` checks the request, takes the seats out of `available_seats` in one atomic step, and saves a `PENDING` booking. Two attendees racing for the last seats cannot both win.

**User story:** "As an attendee, I want my seats held as soon as I start booking, so that nobody else can take them while I pay."

**Feature goal:** A booking endpoint that never oversells, proven by concurrency tests.

**Done looks like:** The rush-case test and the 50-requests test both pass in CI.

### T04.02.01 — Booking route and validation

**Goal:** `POST /api/bookings` exists, only attendees can call it, and its body is validated.

**Depends on:** T04.01.01, E01 (`verifyToken`, `verifyAttendee`, `validate`).

**The story:** Nusrat is an organizer, not an attendee, so she must not be able to book seats. Someone sending `{"quantity": -5}` must be stopped before the database is touched.

**Technical depth:** The route chain is `verifyToken` → `verifyAttendee` → `validate(createBookingSchema, 'body')` → handler.

Request body schema (Zod, server):

| Field | Rule | Error |
|---|---|---|
| `eventId` | a UUID | 400 `{"error":"Validation failed","details":[{"field":"eventId",…}]}` |
| `quantity` | an integer from 1 to 10 | 400 with `field: "quantity"` |

Any other field in the body (for example `price`, `total`, `status`) is **ignored**. The server computes the price itself. The client mirrors the 1–10 rule in its quantity picker (T04.06.01), but only the server rule counts.

API contract:

| Case | Response |
|---|---|
| Success | `201 {"bookingId":"…","checkoutUrl":"https://checkout.stripe.com/…"}` (`checkoutUrl` arrives in F04.03; until then the handler returns `bookingId` only) |
| Not logged in | `401` |
| Logged in as `ORGANIZER` or `ADMIN` | `403 {"error":"Forbidden"}` |
| Invalid body | `400 {"error":"Validation failed", "details":[…]}` |
| Event not found | `404 {"error":"Event not found"}` |
| Event has already started, or not enough seats | `409 {"error":"Not enough seats left"}` (see T04.02.02 for why one message covers both) |

**Output / done looks like:** Supertest tests `organizer cannot book → 403`, `quantity 11 → 400` and `quantity 0 → 400` pass.

### T04.02.02 — The hold transaction (no-oversell rule)

**Goal:** Creating a booking takes the seats and inserts the booking in one transaction, and seats can never be sold twice.

**Depends on:** T04.02.01.

**The story:** "Dhaka Tech Fest 2026" has 3 seats left. Tanvir and Rima each press **Book tickets** for 2 seats at the same moment. Exactly one of them must get the seats; the other must be told "Not enough seats left". The event must end with 1 seat left, never −1.

**Technical depth:**

**Why the obvious way is wrong.** The obvious handler reads the event, checks `available_seats >= quantity` in JavaScript, then writes `available_seats - quantity`. This is read-then-write. Here is what happens when both requests run at the same time:

| Time | Tanvir's request | Rima's request | `available_seats` in the database |
|---|---|---|---|
| t1 | reads the event: 3 left | | 3 |
| t2 | | reads the event: 3 left | 3 |
| t3 | checks 3 ≥ 2: OK | | 3 |
| t4 | | checks 3 ≥ 2: OK | 3 |
| t5 | writes 3 − 2 = 1 | | 1 |
| t6 | | writes 3 − 2 = 1 (from its stale read) | 1 |
| Result | booking created | booking created | **1 seat left, but 4 tickets were sold for 3 seats** |

The total is wrong without any error being raised. If the code instead wrote `available_seats = available_seats - 2`, the second write would try to make it −1. The CHECK constraint from E03 would reject that, but as an unexpected `500` error, not a clear answer.

**The rule we use: one conditional UPDATE.** Inside `prisma.$transaction`, the handler does exactly two steps.

Step 1, take the seats (written with Prisma `updateMany`; this is the SQL it runs):

```sql
UPDATE events
SET    available_seats = available_seats - $quantity,
       updated_at      = now()
WHERE  id = $eventId
  AND  available_seats >= $quantity
  AND  starts_at > now();
-- returns the number of rows changed: 1 = seats taken, 0 = refused
```

Step 2, only if step 1 changed 1 row: insert the booking.

| Column | Value |
|---|---|
| `status` | `PENDING` |
| `quantity` | from the body |
| `unit_price_minor` | the event's `price_minor`, read in the same transaction |
| `total_minor` | `quantity × unit_price_minor` |
| `expires_at` | `now() + 30 minutes` |

If step 1 changed 0 rows, the handler first checks whether the event exists. If it does not, it returns `404`. Otherwise it returns `409 {"error":"Not enough seats left"}`. The same `409` covers an event that has already started: we do not tell the client which condition failed, because an attendee needs the same answer in both cases ("you cannot book this").

**Why this works.** PostgreSQL runs the check (`available_seats >= 2`) and the change (`- 2`) as **one statement** on a locked row:

| Time | Tanvir's transaction | Rima's transaction | `available_seats` |
|---|---|---|---|
| t1 | `UPDATE … WHERE available_seats >= 2`: locks the row, 3 ≥ 2, sets 1 | | 1 (not yet committed) |
| t2 | | `UPDATE …` on the same row: **waits** for Tanvir's lock | 1 |
| t3 | inserts booking, commits, lock released | | 1 |
| t4 | | the wait ends. PostgreSQL **re-checks the WHERE on the new value**: 1 ≥ 2 is false, so 0 rows change | 1 |
| Result | `201` | `409 Not enough seats left` | **1** |

The re-check at t4 is how PostgreSQL behaves at its default isolation level (READ COMMITTED). When an `UPDATE` waits on a row lock, it re-evaluates its `WHERE` against the newest committed version of the row before changing it. There is no window between "check" and "write" in our code, because there is no separate check.

**Rejected alternatives:**

| Alternative | Why not |
|---|---|
| `SELECT … FOR UPDATE`, then check in JavaScript, then `UPDATE` | Also correct, but it takes three steps instead of one and needs the read and write to stay in the same transaction. More to explain, no extra safety. |
| SERIALIZABLE isolation | Correct, but losing transactions fail with serialization errors that must be retried. That adds retry logic for no gain over one atomic statement. |
| Rely only on the CHECK constraint | The CHECK stops negative seats, but it raises a database error (`500`) instead of a clear `409`, and it does nothing in the silent read-then-write case above. It stays as the **last safety net**, not the main rule. |

**Constraints:**

- The transaction must stay short: two statements, no network calls. The Stripe call happens after commit (T04.03.03). A transaction held open during a slow Stripe call would keep the event row locked, and every other booking for that event would wait.
- Holding seats before payment means abandoned checkouts block seats for up to 30 minutes. F04.05 gives them back.

**Output / done looks like:** On "Dhaka Tech Fest 2026" with 100 seats, `POST /api/bookings {"eventId":"…","quantity":2}` as Tanvir returns `201`. Then `SELECT available_seats FROM events WHERE title = 'Dhaka Tech Fest 2026';` returns `98`, and a `PENDING` booking with `total_minor = 100000` exists.

### T04.02.03 — Concurrency tests

**Goal:** Automated tests prove the no-oversell rule under parallel requests.

**Depends on:** T04.02.02.

**The story:** A rule about "the same moment" cannot be proven by clicking in a browser. It needs many requests fired together against a real PostgreSQL.

**Technical depth:** The tests run in CI against the PostgreSQL service container from E00 (a real database, because a mock database would not have row locks). Stripe is mocked (ADR-E04-5). Each test creates its own event and attendees, so tests do not affect each other. The requests are sent in parallel with `Promise.all` over Supertest calls. Prisma's connection pool lets several of them reach PostgreSQL at once.

| Test name | Setup | Action | Must be true |
|---|---|---|---|
| `rush case: 3 left, two parallel requests for 2` | Event with `available_seats = 3`; Tanvir and Rima logged in | Both send `quantity: 2` in parallel | Exactly one `201` and one `409`; `available_seats = 1`; exactly 1 `PENDING` booking |
| `50 parallel single-ticket requests on 10 seats` | Event with 10 seats; 50 attendee users | 50 parallel requests with `quantity: 1` | Exactly 10 × `201` and 40 × `409`; `available_seats = 0`; exactly 10 bookings; the value is never below 0 |
| `cannot book a past event` | Event whose `starts_at` is in the past (inserted directly in the test) | One request | `409`; seats unchanged |
| `price comes from the server` | Event with price 50000 | Body also contains `"total_minor": 1` | Booking `total_minor = 100000` for quantity 2 |

The tests are run 5 times in a row locally (`npx vitest run --repeat 5` or a shell loop; the exact flag is **to be verified**), because a race bug may only show up on some runs.

**Output / done looks like:**

```bash
npm test -- bookings.concurrency
# ✓ rush case: 3 left, two parallel requests for 2
# ✓ 50 parallel single-ticket requests on 10 seats
# ✓ cannot book a past event
# ✓ price comes from the server
```

### Acceptance criteria — F04.02

| AC ID | What must be true | How we prove it |
|---|---|---|
| AC04.02.01 | Only attendees can create bookings. The body is validated on the server, and the price is computed on the server (R4.3, R3.1 bookings create). | Tests `organizer cannot book → 403`, `quantity 11 → 400`, `price comes from the server` pass; CI log saved to `evidence/E04/AC04.02.01/run-01/`. |
| AC04.02.02 | Rush case: with 3 seats left, two parallel requests for 2 seats give exactly one `201` and one `409`, and `available_seats` ends at `1` (R4.3, no-oversell rule). | Test `rush case: 3 left, two parallel requests for 2` passes in 5 runs in a row; output saved to `evidence/E04/AC04.02.02/run-01/`. |
| AC04.02.03 | 50 parallel single-ticket requests on a 10-seat event give exactly 10 successes and 40 `409`s, and `available_seats` ends at `0`, never negative (R4.3). | Test `50 parallel single-ticket requests on 10 seats` passes in 5 runs in a row; output saved to `evidence/E04/AC04.02.03/run-01/`. |
| AC04.02.04 | An event that has already started cannot be booked. | Test `cannot book a past event` passes. |

**Self-test:** Temporarily change the handler to the read-then-write version from the first timeline, and run the rush-case test a few times. It should fail on at least some runs. Undo the change. This shows the test really catches the bug.

---

## 10. F04.03 — Stripe Checkout session

**Sprint:** S2

**The story:** Tanvir now has a `PENDING` booking with 2 seats held, but no way to pay. After this feature, the server creates a Stripe Checkout session for exactly 1,000 BDT and returns its `checkoutUrl`. If Stripe cannot be reached, the server gives the seats back and says so.

**User story:** "As an attendee, I want to pay on a secure payment page, so that my card details are safe and my booking can be confirmed."

**Feature goal:** Every successful `POST /api/bookings` returns a working Stripe payment link, and a Stripe failure never leaves seats stuck.

**Done looks like:** Opening the returned `checkoutUrl` shows Stripe's test payment page with "Dhaka Tech Fest 2026 × 2" and a total of 1,000 BDT.

### T04.03.01 — Stripe account, test keys and currency check

**Goal:** A Stripe account in test mode, with the keys in environment variables and the currency decided.

**Depends on:** nothing in this epic (can start first).

**The story:** The running example uses BDT. Whether that works must be checked before any code depends on it.

**Technical depth:** Things that are **to be verified** at signup:

1. Whether a Stripe account can be opened from Bangladesh with test mode available. If it cannot, the documented fallback is SSLCommerz (index, decisions table). Switching would change F04.03 and F04.04, so this check comes first.
2. Whether Stripe test mode accepts `bdt` as a Checkout currency. If it does not, set `STRIPE_CURRENCY=usd` and change the running example to 5 USD per ticket (`price_minor = 500`) in every epic file.
3. The smallest allowed charge in the chosen currency. 500 BDT and 5 USD are expected to be above it.

New server environment variables (added to `env.js` from E00, which refuses to start without the required ones):

| Variable | Required from | Example (fake) | Where it lives |
|---|---|---|---|
| `STRIPE_SECRET_KEY` | E04 | `sk_test_…` | `.env` locally, Render settings in production. Never on the client. |
| `STRIPE_WEBHOOK_SECRET` | E04 | `whsec_…` | Same. The local value (from `stripe listen`) and the production value (from the Stripe dashboard) are different. |
| `STRIPE_CURRENCY` | E04 | `bdt` | Same. |

CI does not get real keys. Tests mock Stripe, and CI sets fake values only so `env.js` lets the app start.

**Output / done looks like:** `.env.example` lists the three variables with fake values, and an ADR note records the BDT result ("`bdt` accepted" or "switched to `usd`").

### T04.03.02 — The Stripe service wrapper

**Goal:** All Stripe calls go through one module, `src/services/stripe.service.js`.

**Depends on:** T04.03.01.

**The story:** Tests must replace Stripe with a mock (ADR-E04-5). That is easy only if no other file imports the Stripe library directly.

**Technical depth:** The module creates one Stripe client with `STRIPE_SECRET_KEY` and exports exactly these operations. Nothing else in the code imports `stripe`.

| Export | Does | Used by |
|---|---|---|
| `createCheckoutSession({ booking, event })` | Creates a Checkout session (settings in T04.03.03) | T04.03.03 |
| `retrieveCheckoutSession(sessionId)` | Reads a session's current state from Stripe | T04.04.02, T04.05.04 |
| `constructWebhookEvent(rawBody, signature)` | Checks the signature and returns the parsed event, or throws | T04.04.03 |
| `expireCheckoutSession(sessionId)` | Ends an open session early so it can no longer be paid | T04.05.01 |

In tests, `vi.mock('…/stripe.service.js')` replaces the four functions with fakes. Each test sets what the fake returns.

**Output / done looks like:** `grep -rn "from 'stripe'" src/` returns exactly one line, in `stripe.service.js`.

### T04.03.03 — Create the session after the hold commits

**Goal:** `POST /api/bookings` returns `201 {"bookingId","checkoutUrl"}`, and the booking stores its `stripe_session_id`.

**Depends on:** T04.03.02, T04.02.02.

**The story:** Tanvir's seats are held. Now Stripe needs to know exactly what to charge him and where to send him afterwards.

**Technical depth:** Order inside the handler:

1. Hold transaction (T04.02.02) commits. The seats are taken and the `PENDING` booking exists.
2. **After commit**, call `createCheckoutSession`. Calling Stripe inside the transaction would keep the event row locked for the length of a network call, which could be a second or more. Every other booking for that event would wait during that time.
3. Save `session.id` into `bookings.stripe_session_id`.
4. Return `201 {"bookingId": booking.id, "checkoutUrl": session.url}`.

Session settings:

| Setting | Value | Why |
|---|---|---|
| `mode` | `payment` | A one-time payment, not a subscription. |
| `line_items[0].price_data.currency` | `STRIPE_CURRENCY` | — |
| `line_items[0].price_data.unit_amount` | `booking.unit_price_minor` (50000) | From our database snapshot, never from the client. |
| `line_items[0].price_data.product_data.name` | event title ("Dhaka Tech Fest 2026") | Shown on Stripe's page. |
| `line_items[0].quantity` | `booking.quantity` (2) | Stripe computes 2 × 50000 = 100000, which must equal our `total_minor`. T04.04.01 checks this. |
| `metadata.bookingId` | `booking.id` | Links the session back to our booking when the webhook arrives. |
| `client_reference_id` | `booking.id` | A second link, visible in the Stripe dashboard. |
| `expires_at` | `booking.expires_at`, as a Unix timestamp | Same moment as our hold ends (ADR-E04-6). The 30-minute minimum is **to be verified**. |
| `success_url` | `${CLIENT_URL}/bookings/{bookingId}/success?session_id={CHECKOUT_SESSION_ID}` | Stripe replaces `{CHECKOUT_SESSION_ID}` with the real ID. Our server fills in `{bookingId}` before sending. |
| `cancel_url` | `${CLIENT_URL}/events/{eventId}?payment=cancelled` | The attendee's "back" link on Stripe's page. |

The session is created with a Stripe idempotency key equal to `booking.id`. If our request to Stripe times out and we retry, Stripe returns the same session instead of creating a second one. How long Stripe keeps idempotency keys is **to be verified**. It only needs to cover a few seconds of retries.

**Output / done looks like:** As Tanvir, `POST /api/bookings {"eventId":"<Dhaka Tech Fest>","quantity":2}` returns a `checkoutUrl` starting with `https://checkout.stripe.com/`. Opening it shows 1,000 BDT. `SELECT stripe_session_id FROM bookings WHERE id = '<id>';` returns `cs_test_…`.

### T04.03.04 — Compensation when Stripe fails

**Goal:** If creating the Stripe session fails, the booking is cancelled, its seats are given back, and the client gets a clear error.

**Depends on:** T04.03.03.

**The story:** At 10:15, Stripe is unreachable. Tanvir's 2 seats were already held at step 1. Without compensation, those 2 seats would stay blocked for 30 minutes for a booking nobody can pay for.

**Technical depth:** If step 2 (`createCheckoutSession`) throws:

1. In a new transaction, run the **release** step (the same one used by cancel and expiry, T04.05.01):

   ```sql
   UPDATE bookings SET status = 'CANCELLED', cancelled_at = now()
   WHERE id = $bookingId AND status = 'PENDING';     -- 1 row
   UPDATE events SET available_seats = available_seats + $quantity
   WHERE id = $eventId;                               -- only if the first changed 1 row
   ```

2. Log the Stripe error on the server, with the booking ID but without the secret key.
3. Return `502 {"error":"Payment service unavailable"}`. `502` means "a service we depend on failed", which is the truth. `500` would suggest a bug in our own code.

The condition `status = 'PENDING'` makes the release run at most once, even if something else (for example the lazy sweep) touches the same booking.

If the compensation itself fails (the database is down too), the booking stays `PENDING` with no `stripe_session_id`. The lazy sweep (T04.05.04) cancels such bookings after `expires_at`, so the seats come back within about 35 minutes at worst.

**Output / done looks like:** Test `stripe failure releases seats`: the mocked `createCheckoutSession` throws, the response is `502`, the booking is `CANCELLED`, and `available_seats` is back to its value before the request.

### Acceptance criteria — F04.03

| AC ID | What must be true | How we prove it |
|---|---|---|
| AC04.03.01 | `POST /api/bookings` returns a Stripe `checkoutUrl` whose amount equals `total_minor` (1,000 BDT for 2 tickets) (R4.1, R4.2). | Manual run with test keys: response JSON and a screenshot of Stripe's page saved to `evidence/E04/AC04.03.01/run-01/`. |
| AC04.03.02 | When Stripe fails, the client gets `502`, the booking is `CANCELLED`, and the seats are returned. | Test `stripe failure releases seats` passes; output saved to `evidence/E04/AC04.03.02/run-01/`. |
| AC04.03.03 | The Stripe secret key appears only in environment settings, never in Git or in the client. | `git log -p --all \| grep -n "sk_test_"` in both repos shows only the fake value in `.env.example`; output saved to `evidence/E04/AC04.03.03/run-01/`. |
| AC04.03.04 | Exactly one file imports the Stripe library. | `grep -rn "from 'stripe'" src/` output saved to `evidence/E04/AC04.03.04/run-01/`. |

**Self-test:** Put a wrong `STRIPE_SECRET_KEY` in your local `.env`, restart, and book 1 ticket. You should get `502`, and the event's seats should be unchanged afterwards.

---

## 11. F04.04 — Server-side payment verification

**Sprint:** S2

**The story:** Tanvir pays on Stripe's page and is sent to our success page. Today, nothing on our side knows he paid, and the booking stays `PENDING`. After this feature, the server asks Stripe directly, checks every detail, and only then marks the booking `PAID` and writes one `payments` row. This happens no matter how many times the success page reloads or Stripe repeats its webhook.

**User story:** "As an organizer, I want a booking confirmed only when the money has really arrived, so that nobody gets tickets without paying."

**Feature goal:** One idempotent verification function, reached from two entry points: the confirm endpoint and the webhook.

**Done looks like:** After a test-card payment, the booking is `PAID` within a second of the success page loading. Repeating the confirm call or the webhook changes nothing further.

### T04.04.01 — `markBookingPaid`: the one verification function

**Goal:** A single function in `src/services/booking.service.js`, `markBookingPaid(session)`, that verifies a Stripe session and records the payment exactly once.

**Depends on:** T04.03.03, T04.01.02.

**The story:** Two different paths will report Tanvir's payment: his browser (confirm) and Stripe (webhook). If each path had its own logic, they would drift apart, and one might record the payment twice. So both call this one function.

**Technical depth:** The input is a Checkout session object that the **server** got from Stripe: either by calling `retrieveCheckoutSession`, or from a webhook whose signature was checked. It is never a session object sent by the browser.

The function loads the booking named in `session.metadata.bookingId` and performs these checks, in this order:

| # | Check | If it fails | What it stops |
|---|---|---|---|
| 1 | A booking with `id = session.metadata.bookingId` exists | `404`, log a warning | A session from another app on the same Stripe account, or a deleted booking |
| 2 | `session.id === booking.stripe_session_id` | `409`, log a warning | **Replay**: using a real, paid session from a cheap booking to confirm a different booking |
| 3 | `session.payment_status === 'paid'` | `402 {"error":"Payment not completed"}`; booking stays `PENDING` | Confirming before the money arrived (the attendee opened the success URL by hand, or the card was declined) |
| 4 | `session.amount_total === booking.total_minor` | `409`, log an **error** | **Amount tampering**: a session that charged less than the booking's total |
| 5 | `session.currency === STRIPE_CURRENCY` | `409`, log an **error** | Paying 100000 in a cheaper currency |

Check 4 should never fail with our own Checkout sessions, because the server sets the amount. It is still checked, because "verified on the server" (R4.2) means the server compares what Stripe charged with what we expected. It does not just trust that it matches.

When all checks pass, one transaction runs:

```sql
UPDATE bookings
SET    status = 'PAID', paid_at = now(), updated_at = now()
WHERE  id = $bookingId AND status = 'PENDING';
-- 1 row  → first time: continue
-- 0 rows → someone already handled this booking: skip the insert

INSERT INTO payments (booking_id, stripe_session_id, stripe_payment_intent_id, amount_minor, currency)
VALUES ($bookingId, $sessionId, $paymentIntentId, $amountTotal, $currency);
-- runs only when the UPDATE changed 1 row
```

Why this is idempotent:

| Situation | What happens | Result |
|---|---|---|
| First call | `UPDATE` changes 1 row, `INSERT` writes the payment | Booking `PAID`, 1 payment row |
| Second call, after the first finished (page reload, repeated webhook) | `UPDATE` changes 0 rows, because the status is no longer `PENDING`. The insert is skipped. | Returns the current booking. No error, no second row. |
| Two calls at the same moment (webhook and confirm race) | The second `UPDATE` waits on the row lock, then re-checks `status = 'PENDING'` (false) and changes 0 rows | Still 1 payment row |
| Some bug calls the insert twice anyway | The unique constraints on `payments.stripe_session_id` and `payments.booking_id` refuse the second row | The database is the last guard |

**When the update changes 0 rows,** the function looks at the booking's current status:

- **`PAID` or `COMPLETED`:** the payment was already recorded. Return the booking normally.
- **`CANCELLED`:** this should not happen. The hold, the Stripe session and the sweep are aligned so a cancelled booking cannot be paid (T04.05.04). If it does happen, a real payment exists for seats we gave back. The function logs an error tagged `PAID_AFTER_CANCEL` with the booking and session IDs and returns `409 {"error":"Booking was cancelled before payment was confirmed"}`. The fix is a manual refund in the Stripe dashboard, because refunds are out of scope. This branch exists so the mistake is loud, not silent.

**Output / done looks like:** Unit tests in `tests/markBookingPaid.test.js` cover each row of the checks table and the idempotency table. All of them pass.

### T04.04.02 — The confirm endpoint

**Goal:** `POST /api/bookings/:id/confirm {"sessionId"}` lets the success page get an instant, verified answer.

**Depends on:** T04.04.01.

**The story:** Tanvir lands on `/bookings/<id>/success?session_id=cs_test_…`. The page must show `PAID` now, not after the webhook arrives.

**Technical depth:** Route chain: `verifyToken` → `verifyAttendee` → `validate(confirmSchema, 'body')` (`sessionId`: a non-empty string starting with `cs_`) → handler.

1. Load the booking by `:id`. If it does not exist, return `404`. If `booking.attendee_id !== req.user.id`, return `403 {"error":"Forbidden"}`. Rima must not be able to confirm, or even probe, Tanvir's booking.
2. If `sessionId !== booking.stripe_session_id`, return `409` straight away, without calling Stripe.
3. Call `retrieveCheckoutSession(sessionId)`. This is **our server asking Stripe with our secret key**, so the answer cannot be forged by the browser.
4. Pass the session to `markBookingPaid`, and return its result as `200 {"booking": {...}}`.

The `session_id` in the URL is public information. Knowing it does not let anyone confirm anything, because the server checks the real state with Stripe and checks that the booking belongs to the caller.

**Output / done looks like:**

| Call | Response |
|---|---|
| Tanvir, right after paying | `200`, `booking.status = "PAID"` |
| Tanvir, same call again | `200`, same booking, still 1 payment row |
| Tanvir, before paying (session open) | `402 {"error":"Payment not completed"}` |
| Rima, with Tanvir's booking ID | `403` |

### T04.04.03 — The Stripe webhook

**Goal:** `POST /api/payments/webhook` accepts signed Stripe events and handles `checkout.session.completed` and `checkout.session.expired`.

**Depends on:** T04.04.01.

**The story:** Tanvir pays, and then his phone's browser crashes before the success page loads. No confirm call ever comes. Stripe still knows he paid, and tells our server through the webhook.

**Technical depth:**

**The raw-body ordering rule.** In `app.js`, the webhook route must be registered **before** `app.use(express.json())`, with its own body parser: `express.raw({ type: 'application/json' })`. Here is why:

1. Stripe computes the signature over the exact bytes it sent.
2. `express.json()` turns those bytes into a JavaScript object, and the original bytes are gone.
3. Turning the object back into a string can differ from the original (spacing, escaping), so the signature check fails. Every real webhook would then be rejected with `400`.

Registering the route first means `express.json()` never touches this one path. All other routes keep using JSON parsing.

The route has **no** `verifyToken`, because Stripe has no login cookie. The signature is its authentication.

Handler steps:

1. Call `constructWebhookEvent(req.body, req.headers['stripe-signature'])`. If it throws (bad or missing signature), return `400 {"error":"Invalid signature"}`. A request with a bad signature did not come from Stripe.
2. Switch on `event.type`:

   | Event type | Action |
   |---|---|
   | `checkout.session.completed` | `markBookingPaid(event.data.object)`. The session inside a signed event is trusted as Stripe's own data. |
   | `checkout.session.expired` | The expiry path (T04.05.04): cancel the booking if it is still `PENDING`, and give the seats back. |
   | anything else | Ignore. |

3. Return `200 {"received": true}`, even when `markBookingPaid` returned "already processed". Stripe treats any non-2xx answer as a failure and sends the event again later. The exact retry schedule is **to be verified**.
4. If a check inside `markBookingPaid` fails (for example the amount does not match), log it and still return `200`. Sending it again will not fix the data. The error log is where we look.
5. If the database is unreachable, return `500`, so that Stripe retries later.

Stripe may send the same event more than once, and may send events out of order. Idempotency (T04.04.01) and the `WHERE status = 'PENDING'` conditions handle both.

**Output / done looks like:**

```bash
curl -i -X POST http://localhost:5000/api/payments/webhook \
  -H 'Content-Type: application/json' -H 'Stripe-Signature: t=1,v1=fake' -d '{}'
# HTTP/1.1 400 Bad Request
# {"error":"Invalid signature"}
```

### T04.04.04 — Webhooks locally and in production

**Goal:** Webhooks reach the local server during development and the Render server in production.

**Depends on:** T04.04.03.

**The story:** Stripe's servers cannot call `localhost`. And in production, the webhook must reach the Express server even though browsers go through Vercel.

**Technical depth:**

| Where | How the webhook arrives | Secret |
|---|---|---|
| Local | Run `stripe listen --forward-to localhost:5000/api/payments/webhook`. The Stripe CLI receives the events and forwards them. | The CLI prints a `whsec_…` value; put it in the local `.env`. |
| Production | In the Stripe dashboard (test mode), add a webhook endpoint `https://<server-host>/api/payments/webhook` for the events `checkout.session.completed` and `checkout.session.expired`. | The dashboard shows a different `whsec_…`; put it in Render's settings. |

The production endpoint points **straight at Render**, not through the Vercel rewrite. Webhooks are server-to-server and have nothing to do with the browser's cookie. Sending them straight to Render also avoids any chance of the proxy changing the raw body (whether it would is **to be verified**, and not worth testing).

Render's free instance may be asleep when Stripe calls (E00, ADR-E00-3). The first webhook may then time out. Stripe retries it, and in the meantime the confirm endpoint covers the attendee's view. This is one more reason for ADR-E04-2.

Vercel preview deployments use the production server and the same Stripe test account. That is acceptable because everything is test mode. The `success_url` uses `CLIENT_URL`, which is the production client, so a payment started on a preview returns to production. That is a known limitation, accepted.

**Output / done looks like:** `stripe trigger checkout.session.completed` locally shows `--> checkout.session.completed` and `<-- [200]` in the CLI. The Stripe dashboard's webhook page shows `200` responses from Render after a live test payment.

### T04.04.05 — Idempotency and verification tests

**Goal:** Automated tests prove every check and the exactly-once rule.

**Depends on:** T04.04.02, T04.04.03.

**The story:** Duplicate webhooks and page reloads happen in real life but are hard to cause by hand at the right moment. Tests cause them on purpose.

**Technical depth:** All tests mock `stripe.service.js`. The webhook tests make `constructWebhookEvent` return a prepared event, or throw for the bad-signature case.

| Test name | Must be true |
|---|---|
| `markBookingPaid twice → one payment row` | Call twice with the same paid session: booking `PAID`, `SELECT count(*) FROM payments WHERE booking_id = …` is `1` |
| `webhook delivered twice → one payment row` | Two `checkout.session.completed` posts: both answer `200`, one payment row |
| `confirm and webhook in parallel → one payment row` | `Promise.all` of both: one payment row, booking `PAID` |
| `confirm called three times → one payment row` | Three confirm calls: all `200`, one payment row |
| `unpaid session → 402, still PENDING` | `payment_status: 'unpaid'` → `402`, no payment row |
| `amount mismatch → 409, not PAID` | `amount_total: 1` → `409`, booking stays `PENDING`, no payment row |
| `currency mismatch → 409, not PAID` | `currency: 'usd'` when `STRIPE_CURRENCY=bdt` → `409` |
| `session of another booking → 409` | Session ID differs from `booking.stripe_session_id` → `409` |
| `other attendee cannot confirm → 403` | Rima confirms Tanvir's booking → `403` |
| `webhook with bad signature → 400` | Mock throws → `400`, nothing changes |

**Output / done looks like:** All tests above pass in `server-ci`.

### Acceptance criteria — F04.04

| AC ID | What must be true | How we prove it |
|---|---|---|
| AC04.04.01 | A booking becomes `PAID` only after the server has fetched or received the session from Stripe and checked that it is paid, belongs to this booking, and matches the booking's amount and currency (R4.2). | Tests `unpaid session → 402`, `amount mismatch → 409`, `currency mismatch → 409`, `session of another booking → 409` pass; CI log saved to `evidence/E04/AC04.04.01/run-01/`. |
| AC04.04.02 | Only the booking's own attendee can call confirm. | Test `other attendee cannot confirm → 403` passes. |
| AC04.04.03 | Recording a payment is idempotent: two webhooks, three confirms, or a webhook and a confirm at the same moment all leave exactly one `payments` row (R4.2). | The four "→ one payment row" tests pass; output saved to `evidence/E04/AC04.04.03/run-01/`. |
| AC04.04.04 | The webhook rejects requests without a valid Stripe signature. | Test `webhook with bad signature → 400` passes, and the `curl` from T04.04.03 is saved to `evidence/E04/AC04.04.04/run-01/`. |
| AC04.04.05 | A live webhook from Stripe reaches Render and gets `200`. | Screenshot of the Stripe dashboard's webhook delivery log saved to `evidence/E04/AC04.04.05/run-01/`. |

**Self-test:** Locally, with `stripe listen` running, pay for a booking and then close the browser tab **before** the success page loads. Check in `psql` that the booking still becomes `PAID`. This proves the webhook path works alone.

---

## 12. F04.05 — Status changes and hold expiry

**Sprint:** S2

**The story:** Bookings can now become `PAID`, but nothing else can change them. Tanvir cannot back out of an unpaid booking. Nusrat cannot check Tanvir in at the door. Abandoned holds keep seats blocked. After this feature, each allowed status change exists, only the right role can make it, and unpaid holds give their seats back by themselves.

**User story:** "As an organizer, I want each booking to move through clear statuses, changed only by the right person, so that seat counts and check-ins are always correct."

**Feature goal:** The full status flow from the state table below, enforced on the server, plus the rest of booking CRUD.

**Done looks like:** Every allowed change in the state table works, every forbidden change returns `403` or `409`, and abandoned holds release their seats.

### The status flow

The table lists **every** allowed change. Any change not in it is refused.

| From | To | Who | Condition | Side effect |
|---|---|---|---|---|
| (new) | `PENDING` | Attendee (`POST /api/bookings`) | Event upcoming, enough seats, quantity 1–10 | `available_seats` decreases by `quantity`; Stripe session created |
| `PENDING` | `PAID` | Server only (`markBookingPaid`, via confirm or webhook) | Stripe session verified (T04.04.01) | `paid_at` set; one `payments` row |
| `PENDING` | `CANCELLED` | The booking's attendee (`PATCH …/cancel`) | Status is still `PENDING` | `available_seats` increases by `quantity`; `cancelled_at` set; Stripe session expired |
| `PENDING` | `CANCELLED` | Server (expiry webhook or lazy sweep) | Hold ended and Stripe confirms the session is not paid | Same as above |
| `PENDING` | `CANCELLED` | Server (compensation, T04.03.04) | Stripe session could not be created | Same as above |
| `PAID` | `COMPLETED` | The event's organizer (`PATCH …/complete`) | Status is `PAID` | `completed_at` set (check-in) |
| `CANCELLED` | (deleted) | The booking's attendee (`DELETE …`) | Status is `CANCELLED` | Row removed from history |

Refused on purpose:

| Change | Response | Why |
|---|---|---|
| `PAID` → `CANCELLED` | `409 {"error":"Paid bookings cannot be cancelled"}` | That would need a refund, which is out of scope. |
| `COMPLETED` → anything | `409` | A checked-in ticket is final. |
| `CANCELLED` → anything except delete | `409` | Final. |
| Anyone setting `PAID` through an API | No such endpoint exists | Only verified payments make a booking `PAID` (R4.2). |

### T04.05.05 — Read one booking, with the access rule

**Goal:** `GET /api/bookings/:id` returns one booking with its event and payment, to the right people only.

**Depends on:** T04.01.02.

**The story:** The success page needs to show Tanvir his booking. Nusrat needs it at check-in. The admin may look at any booking. Rima must not see Tanvir's booking.

**Technical depth:** Route chain: `verifyToken` → handler. Access rule:

| Caller | Allowed when |
|---|---|
| Attendee | `booking.attendee_id === req.user.id` |
| Organizer | `booking.event.organizer_id === req.user.id` |
| Admin | always |
| anyone else | `403 {"error":"Forbidden"}` |

The loading and the check are written once, as a helper `loadBookingFor(user, id)`, and reused by T04.05.01–03 (see the out-of-order note in section 7). The response includes the event's title and `starts_at`, the booking fields, and the payment (`amount_minor`, `currency`, `created_at`) if there is one.

**Output / done looks like:** Tests `attendee reads own booking → 200`, `other attendee → 403`, `event organizer → 200`, `admin → 200` pass.

### T04.05.01 — Attendee cancels a `PENDING` booking

**Goal:** `PATCH /api/bookings/:id/cancel` cancels the caller's own unpaid booking and gives the seats back.

**Depends on:** T04.05.05.

**The story:** Tanvir booked 2 tickets (98 seats left) but changes his mind before paying. When he cancels, the event must show 100 seats again at once, not in 30 minutes.

**Technical depth:** Route chain: `verifyToken` → `verifyAttendee` → handler. Only the booking's own attendee may cancel; otherwise `403`. The release step, used here and by expiry and compensation:

```sql
-- in one transaction
UPDATE bookings SET status = 'CANCELLED', cancelled_at = now(), updated_at = now()
WHERE  id = $bookingId AND status = 'PENDING';
-- if 1 row changed:
UPDATE events SET available_seats = available_seats + $quantity, updated_at = now()
WHERE  id = $eventId;
```

If the first update changes 0 rows, the booking is no longer `PENDING`, and the request returns `409 {"error":"Only unpaid bookings can be cancelled"}`. Seats are returned only when this request was the one that cancelled the booking, so they can never be returned twice.

After commit, call `expireCheckoutSession(booking.stripe_session_id)`, so the Stripe page can no longer be paid. If that call fails, log it and still return `200`. There is a small window where the attendee could still pay on an open Stripe page. That case ends in `PAID_AFTER_CANCEL` (T04.04.01), which is logged for a manual refund.

**Output / done looks like:** Tanvir cancels his `PENDING` booking of 2: response `200`, status `CANCELLED`, `available_seats` goes from 98 to 100. Cancelling again returns `409`, and seats stay 100.

### T04.05.02 — Organizer checks in a `PAID` booking

**Goal:** `PATCH /api/bookings/:id/complete` lets the event's organizer mark a paid booking as `COMPLETED`.

**Depends on:** T04.05.05.

**The story:** On 15 January 2027, Tanvir arrives at Dhaka Tech Fest. Nusrat checks him in. Another organizer must not be able to check in bookings for Nusrat's event.

**Technical depth:** Route chain: `verifyToken` → `verifyOrganizer` → handler. If `booking.event.organizer_id !== req.user.id`, return `403 {"error":"You can only check in bookings for your own events"}`. Then:

```sql
UPDATE bookings SET status = 'COMPLETED', completed_at = now(), updated_at = now()
WHERE  id = $bookingId AND status = 'PAID';
```

0 rows changed → `409 {"error":"Only paid bookings can be checked in"}`. No date rule is enforced here, so an organizer can check in early, for example at the door before the official start time. The E05 page only shows the button for `PAID` bookings.

**Output / done looks like:** Tests `organizer completes paid booking of own event → 200`, `other organizer → 403`, `complete a PENDING booking → 409`, `attendee calls complete → 403` pass.

### T04.05.03 — Attendee deletes a cancelled booking

**Goal:** `DELETE /api/bookings/:id` removes the caller's own `CANCELLED` booking. This is the "delete" in R3.1.

**Depends on:** T04.05.05.

**The story:** Tanvir's history (E05) shows his cancelled booking. He wants it gone.

**Technical depth:** Route chain: `verifyToken` → `verifyAttendee` → handler. Own booking only (`403` otherwise). Status must be `CANCELLED`, otherwise `409 {"error":"Only cancelled bookings can be deleted"}`. A paid booking has a payment row and money attached, and deleting it would break the admin's payment records (E05).

A cancelled booking has no payment row, because a payment is only written together with the `PAID` status. So deleting it never breaks a foreign key.

**Output / done looks like:** `DELETE` on Tanvir's cancelled booking → `204`. `GET` on the same ID afterwards → `404`. `DELETE` on a `PAID` booking → `409`.

### T04.05.04 — Hold expiry: webhook and lazy sweep

**Goal:** Unpaid holds give their seats back after they expire, and a paid booking is never cancelled by mistake.

**Depends on:** T04.05.01, T04.04.03.

**The story:** Rima books 2 tickets at 10:00, opens Stripe's page, and walks away. Her 2 seats must come back. But Tanvir, who pressed **Pay** at 10:29:50 on his own 10:00 booking, must not lose his seats just because our clean-up ran at 10:30.

**Technical depth:** Two paths cancel expired holds. Both use the release step from T04.05.01.

**Path 1: the `checkout.session.expired` webhook.** Stripe sends this event when a session reaches its `expires_at` without payment. Stripe only sends it for an **unpaid** session, so the handler can release the hold directly: find the booking by `metadata.bookingId` and run the release step (`WHERE status = 'PENDING'` keeps it safe if already cancelled).

**Path 2: the lazy sweep**, for webhooks that never arrived (for example while Render was asleep), and for bookings left without a Stripe session after a failed compensation (T04.03.04). It runs at the start of every `POST /api/bookings`, **before** the hold transaction, so freed seats are available to the new request.

1. Find up to 20 bookings with `status = 'PENDING' AND expires_at < now() - interval '5 minutes'`. The limit keeps one request from doing unbounded work.
2. For each one:
   - If it has a `stripe_session_id`, call `retrieveCheckoutSession`. If Stripe says `payment_status = 'paid'`, call `markBookingPaid` instead of cancelling, because the payment simply has not been recorded yet. Otherwise run the release step.
   - If it has no `stripe_session_id`, run the release step directly.
3. If a Stripe call fails, skip that booking. The next sweep tries again.

**Why the 5-minute grace period.** Consider an attendee who submits payment seconds before the session expires. Stripe accepts the payment, but the `checkout.session.completed` webhook may arrive some seconds later. Without the grace period, a sweep running between those two moments could see an expired, still-`PENDING` booking and give its seats away while the money is already taken. The grace period makes the sweep wait. The Stripe check in step 2 makes it ask before acting. Together, a paid booking cannot be cancelled by the sweep.

| Time | Event | Booking status | Seats |
|---|---|---|---|
| 10:00 | Tanvir books 2 | `PENDING`, `expires_at` 10:30 | 98 |
| 10:29:50 | Tanvir pays on Stripe | `PENDING` | 98 |
| 10:30:00 | Session's own `expires_at` passes; Stripe does **not** expire it, because it is paid | `PENDING` | 98 |
| 10:30:10 | Rima books; sweep runs. Tanvir's booking is expired by only 10 s, inside the grace period, so it is skipped | `PENDING` | 98 |
| 10:30:20 | Webhook `checkout.session.completed` arrives | `PAID` | 98 |
| Had the webhook been lost: 10:36 | Next sweep: past grace, asks Stripe → `paid` → `markBookingPaid` | `PAID` | 98 |

Whether Stripe can still accept a payment that was started just before `expires_at` is **to be verified**. The design above is safe either way.

**Output / done looks like:**

| Test name | Must be true |
|---|---|
| `expired webhook cancels pending and releases seats` | Booking `CANCELLED`; seats back |
| `expired webhook on a PAID booking changes nothing` | Booking stays `PAID`; seats unchanged |
| `sweep cancels unpaid booking expired 6 minutes ago` | Mock session `unpaid` → `CANCELLED`, seats back |
| `sweep skips booking expired 2 minutes ago` | Still `PENDING` |
| `sweep marks paid instead of cancelling` | Mock session `paid` → `PAID`, 1 payment row, seats unchanged |

### T04.05.06 — Turn on E03's event delete guard

**Goal:** `DELETE /api/events/:id` returns `409` when the event has any `PENDING`, `PAID` or `COMPLETED` booking.

**Depends on:** T04.01.01, E03 (the delete route).

**The story:** E03 listed this rule as a placeholder, because the `bookings` table did not exist yet. If Nusrat could delete "Dhaka Tech Fest 2026" after Tanvir paid, his booking would point to nothing and his payment would lose its event.

**Technical depth:** Before deleting, the handler counts `bookings WHERE event_id = $id AND status IN ('PENDING','PAID','COMPLETED')`. If the count is above 0, it returns `409 {"error":"This event has bookings and cannot be deleted"}`. Cancelled bookings do not block deletion; they are deleted together with the event (cascade on `bookings.event_id` for that case is set in T04.01.01's migration). The same rule applies to an admin deleting the event.

**Output / done looks like:** Tests `delete event with a PAID booking → 409` and `delete event with only CANCELLED bookings → 204` pass. E03's placeholder row is marked done.

### Acceptance criteria — F04.05

| AC ID | What must be true | How we prove it |
|---|---|---|
| AC04.05.01 | Each status change is made only by the role in the state table: attendee cancels own `PENDING`, organizer completes `PAID` for own event, server marks `PAID` (R4.3). | Tests from T04.05.01, T04.05.02 and T04.04.05 pass; CI log saved to `evidence/E04/AC04.05.01/run-01/`. |
| AC04.05.02 | Cancelling returns seats exactly once: Tanvir's cancel takes seats from 98 to 100, and a second cancel returns `409` with seats still 100. | Test `cancel twice returns seats once` passes; output saved to `evidence/E04/AC04.05.02/run-01/`. |
| AC04.05.03 | `PAID` cannot be cancelled, and `COMPLETED` and `CANCELLED` are final (R4.3). | Tests for each refused change pass. |
| AC04.05.04 | Bookings have full CRUD with ownership checks: create (`POST`), read (`GET /:id`), update (`cancel`, `complete`), delete (`DELETE` on `CANCELLED`) (R3.1, bookings part). | Tests from T04.05.01–05 pass; output saved to `evidence/E04/AC04.05.04/run-01/`. |
| AC04.05.05 | Expired unpaid holds release their seats, and a paid booking is never cancelled by expiry. | The five tests in T04.05.04 pass; output saved to `evidence/E04/AC04.05.05/run-01/`. |
| AC04.05.06 | An event with active bookings cannot be deleted. | Test `delete event with a PAID booking → 409` passes. |

**Self-test:** In `psql`, set one `PENDING` booking's `expires_at` to 10 minutes ago. Then create another booking through the API, and check that the first one became `CANCELLED` and its seats came back.

---

## 13. F04.06 — Client checkout flow

**Sprint:** S2

**The story:** Every server piece exists, but Tanvir still sees a disabled button. After this feature, he can go from the details page to Stripe and back to a success page that shows his verified booking. This is the complete flow the brief asks for: browse, details, book, pay online, saved to the database (R4.1).

**User story:** "As an attendee, I want to choose how many tickets I want, pay, and see my confirmed booking, so that I know my seats are mine."

**Feature goal:** The client pages and calls that connect E03's details page to the E04 server endpoints.

**Done looks like:** On the live site, Tanvir buys 2 tickets with the test card, and the success page shows `Status: PAID · Total: 1,000 BDT`.

### T04.06.01 — Quantity picker and the real Book button

**Goal:** The details page `/events/[id]` has a working quantity picker and **Book tickets** button.

**Depends on:** E03 (details page), T04.03.03.

**The story:** E03 left the button disabled. Now it must start a real booking, but only for logged-in attendees.

**Technical depth:**

| Who is looking | What the page shows |
|---|---|
| Not logged in | **Log in to book**, linking to `/login?redirect=/events/<id>` (the redirect-back from E01) |
| Attendee | Quantity picker (1 to the smaller of 10 and seats left) and **Book tickets** |
| Organizer or admin | `Only attendees can book tickets`, no button |
| Anyone, 0 seats left | `Sold out`, no button |

Client validation mirrors the server: quantity is an integer from 1 to 10 and at most the seats shown. The page also shows the total before booking, computed only for display: 2 × 500 = `1,000 BDT`. The server computes the real total itself.

**Output / done looks like:** Logged in as Tanvir, the page shows the picker. Logged out, the button links to login with the redirect.

### T04.06.02 — Create the booking and go to Stripe

**Goal:** Pressing **Book tickets** calls `POST /api/bookings` and sends the browser to `checkoutUrl`.

**Depends on:** T04.06.01.

**The story:** Tanvir presses the button once, and must neither double-book nor get stuck on a silent error.

**Technical depth:**

1. When pressed, the button is disabled and shows `Booking…`. A double click must not create two bookings, and therefore two holds.
2. Call `POST /api/bookings` with `{eventId, quantity}`.
3. Handle the response:

   | Response | What the page does |
   |---|---|
   | `201` | `window.location.assign(checkoutUrl)`, a full page change to Stripe |
   | `409` | Shows `Not enough seats left`, and reloads the seat count |
   | `401` | Goes to `/login?redirect=/events/<id>` |
   | `502` | Shows `Payment service unavailable, please try again`, and re-enables the button |
   | Other | Shows the server's `error` text |

**Output / done looks like:** Pressing the button opens Stripe's page showing 1,000 BDT. With the network throttled, the button shows `Booking…` and cannot be pressed again.

### T04.06.03 — The success page

**Goal:** `/bookings/[id]/success` confirms the payment through the server and shows the result.

**Depends on:** T04.06.02, T04.04.02.

**The story:** Stripe sends Tanvir to `/bookings/<id>/success?session_id=cs_test_…`. The page must not just say "Thank you". It must show what the server verified.

**Technical depth:** `/bookings/*` is a private path (E01 middleware), so a logged-out visitor is sent to login and back. On load, the page:

1. reads `session_id` from the URL;
2. calls `POST /api/bookings/<id>/confirm {"sessionId"}`;
3. shows one of these states:

| State | Shown |
|---|---|
| Loading | `Confirming your payment…` |
| `200`, status `PAID` | `Status: PAID · Total: 1,000 BDT`, event title and date, number of tickets, link `Go to my dashboard` |
| `402` | `Payment not completed yet.` and a **Check again** button that repeats the confirm call (the webhook may still be on its way) |
| `403` / `404` | `Booking not found` |
| Network error | `Could not reach the server` and **Check again** |

The page never shows `PAID` unless the server's response says `PAID`. Reloading the page is safe, because the confirm endpoint is idempotent (AC04.04.03).

**Output / done looks like:** After a test-card payment, the page shows `Status: PAID · Total: 1,000 BDT`. Reloading it five times still shows the same, and `payments` still has one row for the booking.

### T04.06.04 — Payment cancelled message

**Goal:** When the attendee presses "back" on Stripe's page, the details page explains what happened.

**Depends on:** T04.06.02.

**The story:** Rima opens Stripe's page and presses the back link. She lands on `/events/<id>?payment=cancelled`.

**Technical depth:** When `payment=cancelled` is in the URL, the details page shows: `Payment was not completed. Your seats are held until the booking expires (30 minutes), or you can cancel it from your dashboard.` The "my bookings" list where she can cancel arrives in E05. Until then, this message is the only notice. The query parameter is removed from the URL after the message is shown, so a reload does not show it again.

**Output / done looks like:** Pressing back on Stripe's page shows the message on the event page.

### T04.06.05 — Live end-to-end test

**Goal:** The full flow works on the live site with Stripe test mode.

**Depends on:** T04.06.03, T04.04.04 (production webhook), Render and Vercel environment variables set (`STRIPE_*` on Render).

**The story:** Everything worked locally. The deadline submission is judged on the live links.

**Technical depth:** On the live client, logged in as Tanvir:

1. Open "Dhaka Tech Fest 2026" and note the seats left.
2. Book 2 and pay with `4242 4242 4242 4242`, any future expiry date and any CVC.
3. Check that the success page shows `PAID` and 1,000 BDT.
4. Check that the details page shows 2 fewer seats.
5. Check that the Stripe dashboard (test mode) shows the payment, and that the webhook delivery log shows `200` from Render.

Then repeat with the decline test card `4000 0000 0000 0002`. Stripe shows a decline. The booking stays `PENDING`, and its seats come back after expiry. Stripe's test card numbers are **to be verified** against the current Stripe documentation.

**Output / done looks like:** Screenshots of each step, saved as evidence (AC04.06.03).

### Acceptance criteria — F04.06

| AC ID | What must be true | How we prove it |
|---|---|---|
| AC04.06.01 | Only logged-in attendees see the Book button. Others see the right message, and logged-out users are sent to login and back to the event. | Screenshots for the four viewer types saved to `evidence/E04/AC04.06.01/run-01/`. |
| AC04.06.02 | The success page shows `PAID` only when the server says so, and shows `Payment not completed yet` for an unpaid session. | Screenshots of both states saved to `evidence/E04/AC04.06.02/run-01/`. |
| AC04.06.03 | On the live site, the full flow works: browse → details → book 2 → pay with the test card → success page shows `PAID · 1,000 BDT` → seats down by 2 → one `payments` row (R4.1, R4.2). | Screenshots, the Stripe dashboard payment, the webhook log, and the `SELECT` result saved to `evidence/E04/AC04.06.03/run-01/` with the date and both commit IDs. |
| AC04.06.04 | A double click on **Book tickets** creates only one booking. | Network tab screenshot showing one `POST /api/bookings`, saved to `evidence/E04/AC04.06.04/run-01/`. |

**Self-test:** On the live site, book 1 ticket, press back on Stripe's page, and check the cancelled message. Then reload the success URL of an earlier paid booking and check it still says `PAID`.

---

## 14. Epic exit checklist

- [ ] All ACs from AC04.01.01 to AC04.06.04 pass, with evidence saved
- [ ] The rush-case and 50-request tests passed 5 runs in a row
- [ ] ADR-E04-1 to ADR-E04-6 written in `docs/adr/`, including the BDT/USD result
- [ ] CI green on `main` in both repos
- [ ] `.env.example` in the server repo lists `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`, `STRIPE_CURRENCY`
- [ ] Production webhook registered in Stripe, pointing at Render
- [ ] Placeholders in section 5 are still accurate
- [ ] Demo works: buy 2 tickets on the live site with the test card and see `PAID`
- [ ] `epic/E04-booking-payment` deleted in both repos, after its last PR merges

---

## 15. What the next epic picks up

After E04, money and seats are correct, but they are hard to see. Tanvir paid for 2 tickets, but after closing the success page he has no list of his bookings and cannot cancel an unpaid booking from the website. Nusrat earned 1,000 BDT, but her dashboard still shows placeholder cards, and she has no page to check Tanvir in. The admin cannot see any payment without opening `psql`.

**E05 — [E05-dashboards-and-history.md](E05-dashboards-and-history.md)** fixes this. It adds:

- `GET /api/bookings/mine` and the attendee's booking history page. Each booking shows a payment status derived from its booking status (`PENDING` → "Awaiting payment", `PAID`/`COMPLETED` → "Paid", `CANCELLED` → "Not paid"), with buttons for E04's cancel and delete endpoints.
- `GET /api/organizer/bookings` and the organizer's bookings page, with a check-in button that calls E04's `PATCH /api/bookings/:id/complete`.
- `GET /api/admin/payments`, listing every row of the `payments` table.
- Stats APIs and stat cards with real numbers: after Tanvir's booking, Nusrat sees tickets sold 2, revenue 1,000 BDT, seats remaining 98, and the admin sees revenue 1,000 BDT and 1 payment.

What E05 reuses from E04:

- the `bookings` and `payments` tables, unchanged;
- the `BookingStatus` values and the state table;
- `loadBookingFor` and the access rules from T04.05.05;
- the cancel, complete and delete endpoints;
- the amounts stored in minor units, which E05 formats for display.
