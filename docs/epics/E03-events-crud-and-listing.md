# E03 — Events CRUD and listing

| Field | Value |
|---|---|
| Epic ID | E03 |
| Owner | Both repos: `istiak133/Event_tickets` (client) and `istiak133/Event_tickets-server` (server) |
| Depends on | E00 (skeleton, CI, deploy), E01 (users, JWT cookie, `verifyToken`, `verifyRole`, `validate`), E02 (dashboard shell, role menus, organizer dashboard path) |
| Sprint | S2 (24 December 2026, morning, first part) |
| Features | F03.01 Events table and migration · F03.02 Organizer create, edit and delete with ownership · F03.03 Public listing API with search, filter, sort and pagination · F03.04 Listing page and details page · F03.05 Organizer "My events" pages with forms and client validation |
| Release gate | E04 does not start until AC03.03.01 (listing API) and AC03.02.03 (ownership check) pass, because bookings point at events and trust their `available_seats`. |
| Brief items | R3.1 (events part), R3.2, R3.3, R3.4 |
| Branch | `epic/E03-events` in both repos |
| Source documents | `_Web Instructor Trainee.pdf`, `epic-writing-rules.md`, [README.md](README.md) (the epic index), [E02-roles-and-admin.md](E02-roles-and-admin.md) |

---

## 1. The story so far

Nusrat can now register as an organizer, log in, and land on `/dashboard/organizer` with her own menu: Overview, My events, Bookings. Tanvir and Rima can register as attendees and land on `/dashboard/attendee`. The admin, `admin@eventtickets.test`, can list users, change a role and block a user.

What earlier epics built:

- **E00:** two repos, protected `main`, CI on every PR, live client on Vercel and live server on Render, the `/api/*` rewrite, `GET /api/health`.
- **E01:** the `users` table, register and login with email or Google, a JWT in the httpOnly cookie `token`, `verifyToken`, `verifyRole` (with `verifyAdmin`, `verifyOrganizer`, `verifyAttendee`), the `validate(schema, source)` middleware with Zod, and private pages that redirect to login and back.
- **E02:** role dashboards with a sidebar, `/dashboard` redirecting by role, the admin user pages, and the admin seed.

What is still missing for the user:

- Nusrat clicks "My events" and sees an empty page. There is no `events` table, so she cannot publish "Dhaka Tech Fest 2026".
- The home page `/` still shows only the health line from E00. Tanvir has nothing to browse.
- There is no way to search, filter or sort events, and no details page.

---

## 2. What this epic is about

### The problem

An event ticket app without events is empty. Nusrat needs to create an event with 100 seats at 500 BDT, fix a typo in it later, and delete it if it is cancelled. Nobody else may change her event. Tanvir needs to find it among many events, by typing "tech", picking the category `TECH`, or sorting by date. The brief asks for all of this: full CRUD (R3.1), ownership checks on the server (R3.2), server-side search, filter, sort and pagination on the main listing (R3.3), and validation on both sides (R3.4).

CRUD means the four basic operations on stored data: **C**reate, **R**ead, **U**pdate and **D**elete.

### Why now

E04 lets Tanvir book seats. A booking points at an event and changes its `available_seats`. So the `events` table, its seat columns and the details page must exist first. E01 and E02 had to come before this epic, because creating an event needs a logged-in user with the `ORGANIZER` role, and the ownership check compares the event's `organizer_id` with the logged-in user's id.

### What we will solve

1. Create the `events` table, with a database rule that `available_seats` can never be below 0 or above `total_seats`.
2. Let an organizer create, edit and delete events, and let only the owner change an event.
3. Let the admin delete any event.
4. Serve a public listing of upcoming events, with search, filter, sort and pagination done on the server.
5. Show that listing on the home page, with filters kept in the URL, and a details page for each event.
6. Give the organizer "My events" pages with forms that validate input before sending it.

### What we will NOT do

| Not in E03 | Done in |
|---|---|
| Booking tickets, holding seats, the "Book tickets" button working | E04 — [E04-booking-and-payment.md](E04-booking-and-payment.md) |
| Blocking delete when bookings exist (the rule is written here, but the `bookings` table does not exist yet) | E04 — [E04-booking-and-payment.md](E04-booking-and-payment.md) |
| Stats on dashboards, the admin "Events" page with all events | E05 — [E05-dashboards-and-history.md](E05-dashboards-and-history.md) |
| Final responsive polish, skeleton loaders on every page, demo events seed | E06 — [E06-polish-and-submission.md](E06-polish-and-submission.md) |
| Event images (`image_url`) | Bonus, only if E06 ends with time left |

---

## 3. Epic goal and what "done" looks like

**Goal:** Organizers manage their own events through the API and the dashboard. Anyone can browse upcoming events on the home page, with search, filter, sort and pagination done by the server.

**Done looks like:**

1. Logged in as Nusrat, `POST /api/events` with the Dhaka Tech Fest 2026 data returns `201`, and the event has `total_seats: 100`, `available_seats: 100`, `price_minor: 50000`.
2. Logged in as Tanvir, `PATCH /api/events/<id>` returns `403`. Logged in as another organizer, it returns `403 {"error":"You can only change your own events"}`.
3. `GET /api/events?search=tech&category=TECH&sort=price_asc&page=1&limit=9` returns `200` with `items`, `total`, `page`, `limit`, `totalPages`, and Dhaka Tech Fest 2026 is in `items`.
4. `GET /api/events?sort=cheapest` returns `400` with a `details` entry for `sort`.
5. On the live client, `/` shows event cards. Typing "tech" in the search box changes the URL to `/?search=tech`, and the browser's Back button restores the previous list.
6. On `/dashboard/organizer/events/new`, submitting the form with a title of 2 characters shows an error under the field, and no request is sent.

---

## 4. Before you start, learn these

Each concept below only uses ideas from the rows above it.

| Concept | Plain meaning | Needed by |
|---|---|---|
| CRUD | The four basic operations on stored data: create, read, update, delete. In HTTP they are usually `POST`, `GET`, `PATCH` (or `PUT`), `DELETE`. | F03.02 |
| Prisma model and migration | A model in `schema.prisma` describes one table. A migration is a SQL file Prisma generates from the change, which `prisma migrate deploy` runs on a database. Migrations are kept in Git, so every database gets the same tables in the same order. | T03.01.01 |
| Enum | A column type that only allows a fixed list of values, for example `EventCategory` allows only `TECH`, `MUSIC`, `SPORTS`, `EDUCATION`, `BUSINESS`, `OTHER`. | T03.01.01 |
| CHECK constraint | A rule stored in the database that every row must satisfy. If an insert or update breaks it, the database rejects the whole statement. Example: `available_seats >= 0`. | T03.01.02 |
| Index | An extra structure the database keeps so it can find rows by a column quickly, without reading the whole table. It costs a little extra time on every write. | T03.01.02 |
| Transaction | A group of database statements that either all succeed or all fail. Nobody sees a half-finished state. | T03.02.03 |
| Ownership check | Before changing a row, the server compares the row's owner (`organizer_id`) with the logged-in user (`req.user.id`). A valid token alone is not enough. | T03.02.03 |
| Query string | The part of a URL after `?`, made of `key=value` pairs joined by `&`, for example `?search=tech&page=2`. | T03.03.01 |
| Server-side search, filter, sort, pagination | The server, not the browser, decides which rows match, in which order, and which slice to send. The browser receives only one page of results. | T03.03.02 |
| Offset pagination | Pages are chosen with `page` and `limit`. The server skips `(page − 1) × limit` rows and returns the next `limit` rows. | T03.03.03 |
| ILIKE / case-insensitive contains | A PostgreSQL comparison that matches text anywhere inside a column and ignores upper and lower case. `title ILIKE '%tech%'` matches "Dhaka Tech Fest 2026". Prisma writes it as `contains` with `mode: 'insensitive'`. | T03.03.02 |
| Zod schema | A description of the expected shape of data (fields, types, lengths). `schema.safeParse(data)` returns either the clean data or a list of errors. We already use it on the server since E01. | T03.02.01, T03.05.02 |
| Client-side validation | Checking a form in the browser before sending it, so the user sees mistakes at once. It is for the user's convenience only. Anyone can skip the browser and call the API directly, so the server always checks again. | T03.05.02 |
| Debounce | Waiting until the user stops typing for a set time (here 400 ms) before acting. Without it, typing "tech" would send 4 requests. | T03.04.01 |
| Dynamic route | A Next.js folder name in square brackets, such as `src/app/events/[id]/page.js`. It matches any value, and the page receives it as `params.id`. | T03.04.02 |

---

## 5. What is real and what is a placeholder

| Part | What it is in E03 | Becomes real in |
|---|---|---|
| `events` table, its CHECK constraint and indexes | Real | — |
| Create, edit, delete and list APIs | Real | — |
| "Delete is blocked when the event has bookings" (409) | Written as a rule and a test name, but there is no `bookings` table yet, so every delete by the owner succeeds | E04 (F04.01 adds `bookings`, and the delete handler adds the check) |
| "Book tickets" button on `/events/[id]` | Shown but disabled, with the text "Booking opens soon" | E04 (F04.06) |
| "Seats left" on cards and details page | Real value from `available_seats`, but it never changes yet, because nothing books seats | E04 (seat hold) |
| Organizer Overview stat cards | Still the placeholders from E02 | E05 |
| Admin "Events" menu item | Still links to a placeholder page | E05 (F05.04) |
| Health line from E00 on `/` | Moved into the page footer as a small "Server: ok" line | E06 decides whether to keep it |
| Demo events on the live site | Only the events typed in by hand while testing | E06 (F06.04 demo seed) |
| `image_url` column | Exists, always `null`, not shown in forms | Bonus, if time allows |

---

## 6. Decisions to make (ADRs)

Every choice below is **proposed, decided in an ADR** in `docs/adr/` during this epic.

| ADR ID | Decision | Proposed choice | Main alternative | Why |
|---|---|---|---|---|
| ADR-E03-1 | How pages of results are chosen | Offset pagination with `page` and `limit` | Cursor pagination (the client sends the id of the last row it saw, and the server returns rows after it) | The brief asks for pagination on a listing with page numbers, and offset pagination gives "page 2 of 5" directly. Cursor pagination is faster for very deep pages and stable when rows are added, but cannot jump to page 4. With tens or hundreds of events, the speed difference does not matter. |
| ADR-E03-2 | Where validation schemas live | The Zod schemas are written twice on purpose: once in the client (`src/lib/validation/event.js`) and once in the server (`src/validation/event.schema.js`). The server copy is the source of truth. | One shared npm package used by both repos | We have two repos (index, section 2). A shared package needs publishing or a Git dependency and a version bump for every change, which costs time we do not have. The risk is that the two copies drift. The mitigation: the server rejects anything wrong anyway, and AC03.05.02 checks both with the same bad inputs. |
| ADR-E03-3 | Where the listing's filters are kept on the client | In the URL query string (`/?search=tech&category=TECH&page=2`) | In React state only | The URL survives a reload, can be shared, and the Back button works. React state is lost on reload, and a reload must not break anything (R5.2). |
| ADR-E03-4 | How search works | Case-insensitive contains (`ILIKE '%term%'`) on `title`, `venue` and `city`, combined with OR | PostgreSQL full-text search (`tsvector`, `to_tsquery`) | Contains is simple to explain and needs no extra column. It also finds part of a word: "tec" finds "Tech". Full-text search ranks results and handles word forms ("festivals" finds "festival"), but needs a generated column and a special index. With hundreds of rows, a contains scan is fast enough. If the table grows large, a `pg_trgm` index can make `ILIKE` fast later. |
| ADR-E03-5 | Who may delete an event | The owner organizer, and the admin | Owner only | The admin must be able to remove a fake or abusive event. Editing stays owner only: the admin removes content but does not write it. |

---

## 7. Order of work

All of E03 is in sprint S2. The server side comes first, because the client pages need real API answers.

```
F03.01 Events table and migration                  (server)
  T03.01.01 Prisma model and enum
  T03.01.02 migration with CHECK constraint and indexes
      │
      ├──► F03.02 Organizer create, edit, delete        (server)
      │      T03.02.01 Zod schemas (server copy)
      │      T03.02.02 POST /api/events and GET /api/organizer/events
      │      T03.02.03 PATCH /api/events/:id (ownership + seat-edit rule)
      │      T03.02.04 DELETE /api/events/:id (owner or admin)
      │
      └──► F03.03 Public listing API                    (server)
             T03.03.01 query schema
             T03.03.02 where-clause: upcoming + search + filters
             T03.03.03 sort and pagination
             T03.03.04 GET /api/events/:id
                     │
                     ▼
F03.04 Listing page and details page               (client)
  T03.04.01 listing page with URL filters
  T03.04.02 details page /events/[id]
                     │
                     ▼
F03.05 Organizer "My events" pages                 (client)
  T03.05.01 My events table page
  T03.05.02 Zod schemas (client copy) and the event form
  T03.05.03 new and edit pages, delete button
```

**Out-of-order note:** F03.03 does not depend on F03.02. Both need only F03.01, so they can be built in either order. We build F03.02 first, because the listing tests need events to exist, and the easiest way to create them in a test is through `POST /api/events`.

**Pull requests in this epic:**

| Repo | PR | Contains |
|---|---|---|
| Server | `E03 · F03.01 Events table and migration` | T03.01.01–02 |
| Server | `E03 · F03.02 Organizer event CRUD with ownership` | T03.02.01–04 and their tests |
| Server | `E03 · F03.03 Public event listing API` | T03.03.01–04 and their tests |
| Client | `E03 · F03.04 Event listing and details pages` | T03.04.01–02 |
| Client | `E03 · F03.05 Organizer My events pages` | T03.05.01–03 |

All PRs go from `epic/E03-events` into `main`, one after another. After each merge, run `git pull origin main` on the branch (index, section 8).

---

## 8. F03.01 — Events table and migration

**Sprint:** S2

**The story:** The database has only the `users` table from E01. Nusrat's "Dhaka Tech Fest 2026" has nowhere to live. After this feature, an `events` table exists in development, in CI and on Neon. The database itself refuses any row whose `available_seats` is negative or larger than `total_seats`.

**User story:** "As an organizer, I want my events stored safely with their seat counts, so that the numbers attendees see are always valid."

**Feature goal:** The `Event` model, the `EventCategory` enum, and a migration that adds the table, its CHECK constraint and three indexes.

**Done looks like:** `npx prisma migrate deploy` applies the migration with no errors, and a manual insert with `available_seats = -1` is rejected.

### T03.01.01 — Prisma model and enum

**Goal:** `schema.prisma` has the `EventCategory` enum and the `Event` model, linked to `User`.

**Depends on:** E01 (the `User` model).

**The story:** Prisma needs a model before it can create the table or give us functions like `prisma.event.create`.

**Technical depth:** The model is named `Event` and mapped to the table `events` with `@@map("events")`. Each field is mapped to a snake_case column with `@map`, the same convention as `users` in E01. This is the column table the model must produce:

| Column | Type | Rule |
|---|---|---|
| `id` | uuid, primary key | generated by default |
| `organizer_id` | uuid, foreign key → `users.id` | required; the owner |
| `title` | text | 3–120 characters |
| `description` | text | 20–2000 characters |
| `category` | `EventCategory` | `TECH`, `MUSIC`, `SPORTS`, `EDUCATION`, `BUSINESS`, `OTHER` |
| `venue` | text | 2–120 characters |
| `city` | text | 2–60 characters |
| `starts_at` | timestamptz | must be in the future when created |
| `total_seats` | integer | 1–10000 |
| `available_seats` | integer | equals `total_seats` on create; 0 ≤ value ≤ `total_seats` |
| `price_minor` | integer | 1–10,000,000 (minor units: 500 BDT = 50000) |
| `image_url` | text, nullable | bonus; always `null` in E03 |
| `created_at`, `updated_at` | timestamptz | set by Prisma (`@default(now())`, `@updatedAt`) |

`timestamptz` stores a moment in time with a time zone. The database keeps it in UTC, so "15 January 2027, 10:00 Dhaka time" is the same moment for every server.

The length and range rules in this table are enforced by Zod on the server (T03.02.01), not by the database. Only the seat rule is also in the database (T03.01.02), because seats are the number that bookings change concurrently in E04.

Money is stored as an integer in minor units, never as a decimal number. Floating-point numbers cannot hold most decimal fractions exactly. 0.1 + 0.2 gives 0.30000000000000004 in JavaScript. Integers have no such error. Stripe also expects amounts in minor units (E04).

The relation on `User` is `events Event[]`, so an organizer's events can be read with Prisma's `include`. Deleting a user is not a feature in this project, so the foreign key uses the default "restrict" behaviour: the database refuses to delete a user who owns events.

**Output / done looks like:** `npx prisma validate` prints `The schema at prisma/schema.prisma is valid`.

### T03.01.02 — Migration with CHECK constraint and indexes

**Goal:** A migration creates `events` with the seat CHECK constraint and indexes on `starts_at`, `category` and `organizer_id`.

**Depends on:** T03.01.01.

**The story:** In E04, Tanvir and Rima book the last seats at the same moment. The server code prevents overselling, and this constraint is the last safety net if that code has a bug.

**Technical depth:** Run `npx prisma migrate dev --create-only --name add_events`. That writes the SQL file without applying it. Prisma's schema language cannot express a CHECK constraint, so we add one line by hand at the end of the generated SQL:

```sql
ALTER TABLE "events"
  ADD CONSTRAINT "events_available_seats_check"
  CHECK ("available_seats" >= 0 AND "available_seats" <= "total_seats");
```

Then `npx prisma migrate dev` applies it locally. CI and Render apply it with `npx prisma migrate deploy` (added in E01).

Indexes, declared in the model with `@@index`:

| Index on | Why |
|---|---|
| `starts_at` | Every listing query filters `starts_at > now()` and sorts by it by default. |
| `category` | The category filter. |
| `organizer_id` | "My events" (`GET /api/organizer/events`) and the ownership lookups. |

What breaks without the CHECK: if a future bug decrements seats twice, `available_seats` becomes `-1`, and the event shows "-1 seats left" while selling tickets that do not exist. With the CHECK, that statement fails, the transaction rolls back, and the server returns an error instead of storing a wrong number.

**Output / done looks like:**

```sql
-- in psql or the Neon SQL editor, after inserting one valid event:
UPDATE events SET available_seats = -1 WHERE title = 'Dhaka Tech Fest 2026';
-- ERROR:  new row for relation "events" violates check constraint "events_available_seats_check"
```

### Acceptance criteria — F03.01

| AC ID | What must be true | How we prove it |
|---|---|---|
| AC03.01.01 | The `events` table exists with every column in T03.01.01, in development, in CI and on Neon (R3.1, events part). | `\d events` output from the local database and from Neon saved to `evidence/E03/AC03.01.01/run-01/` with the commit ID and date. CI run link for the PR. |
| AC03.01.02 | The database rejects `available_seats` below 0 or above `total_seats`. | Test `events check constraint rejects negative seats` (a raw update inside a test) passes. The SQL error from T03.01.02 is saved to `evidence/E03/AC03.01.02/run-01/`. |
| AC03.01.03 | The three indexes exist. | `\di events*` output saved to `evidence/E03/AC03.01.03/run-01/`. |

**Self-test:** Try to set `available_seats` to `101` on an event with `total_seats = 100` and check that the database refuses.

---

## 9. F03.02 — Organizer create, edit and delete with ownership

**Sprint:** S2

**The story:** The table exists, but nothing writes to it. After this feature, Nusrat can create Dhaka Tech Fest 2026 through the API, list her own events, edit them, and delete them. Another organizer, Tanvir as an attendee, or a request with no cookie all get rejected. The admin can delete any event but cannot edit one.

**User story:** "As an organizer, I want to create, edit and delete my own events, and be sure no one else can change them, so that my event details stay correct."

**Feature goal:** Four protected routes (`POST /api/events`, `GET /api/organizer/events`, `PATCH /api/events/:id`, `DELETE /api/events/:id`) with server-side validation and ownership checks.

**Done looks like:** The ownership test matrix in AC03.02.03 passes in CI.

### T03.02.01 — Zod schemas (server copy)

**Goal:** `src/validation/event.schema.js` exports `createEventSchema`, `updateEventSchema` and `eventIdParamsSchema`.

**Depends on:** T03.01.01, E01 (`validate` middleware).

**The story:** Without validation, a request with `total_seats: -5` or a 10 MB description would reach the database. R3.4 requires validation on the server.

**Technical depth:**

| Field | Create rule | Update rule |
|---|---|---|
| `title` | string, trimmed, 3–120 | optional, same rule |
| `description` | string, trimmed, 20–2000 | optional, same rule |
| `category` | one of the `EventCategory` values | optional, same rule |
| `venue` | string, trimmed, 2–120 | optional, same rule |
| `city` | string, trimmed, 2–60 | optional, same rule |
| `startsAt` | ISO 8601 date-time string, converted to a date, must be later than now | optional, same rule |
| `totalSeats` | integer, 1–10000 | optional, same rule, plus the seat-edit rule in T03.02.03 |
| `priceMinor` | integer, 1–10,000,000 | optional, same rule |

- The API uses camelCase field names in JSON (`startsAt`). The database uses snake_case columns (`starts_at`). Prisma's `@map` translates between them, so the handler never writes SQL names.
- Unknown fields are rejected (Zod `.strict()`). A client cannot send `organizerId` or `availableSeats` to take over an event or set its own seat count. `organizer_id` always comes from `req.user.id`, and `available_seats` is always computed by the server.
- An update with no fields at all is a `400`.
- `eventIdParamsSchema` checks that `:id` is a UUID. Otherwise Prisma would throw on a malformed id, and the user would see a `500` instead of a `404`.

Error response (from the E01 `validate` middleware):

```json
{
  "error": "Validation failed",
  "details": [{ "field": "totalSeats", "message": "Number must be greater than or equal to 1" }]
}
```

**Output / done looks like:** Unit tests `createEventSchema rejects short title`, `rejects past startsAt`, `rejects unknown field organizerId` pass.

### T03.02.02 — `POST /api/events` and `GET /api/organizer/events`

**Goal:** An organizer can create an event and list their own events, including past ones.

**Depends on:** T03.02.01, E01 (`verifyToken`, `verifyOrganizer`).

**The story:** Nusrat publishes "Dhaka Tech Fest 2026": category `TECH`, venue "ICCB", city "Dhaka", 15 January 2027 at 10:00 Dhaka time, 100 seats, 500 BDT.

**Technical depth:**

| Route | Middleware chain | Success | Failure |
|---|---|---|---|
| `POST /api/events` | `verifyToken` → `verifyOrganizer` → `validate(createEventSchema, 'body')` | `201` with the created event | `401` no cookie · `403 {"error":"Forbidden"}` not an organizer · `400` validation |
| `GET /api/organizer/events` | `verifyToken` → `verifyOrganizer` | `200 {"items":[...]}`, newest `starts_at` first, past events included | `401` · `403` |

On create, the handler sets `organizer_id = req.user.id` and `available_seats = total_seats`. A blocked organizer never reaches this handler, because `verifyToken` returns `403 {"error":"Account blocked"}` first (E01).

Example request and response:

```http
POST /api/events
Content-Type: application/json
Cookie: token=<Nusrat's JWT>

{
  "title": "Dhaka Tech Fest 2026",
  "description": "A one-day festival of talks and workshops on web, AI and cloud.",
  "category": "TECH",
  "venue": "ICCB",
  "city": "Dhaka",
  "startsAt": "2027-01-15T04:00:00.000Z",
  "totalSeats": 100,
  "priceMinor": 50000
}
```

```json
201 Created
{
  "id": "6f1c2a9e-4b7d-4c1e-9a55-2d8e0f3b7c11",
  "organizerId": "<Nusrat's user id>",
  "title": "Dhaka Tech Fest 2026",
  "description": "A one-day festival of talks and workshops on web, AI and cloud.",
  "category": "TECH",
  "venue": "ICCB",
  "city": "Dhaka",
  "startsAt": "2027-01-15T04:00:00.000Z",
  "totalSeats": 100,
  "availableSeats": 100,
  "priceMinor": 50000,
  "imageUrl": null,
  "createdAt": "2026-12-24T03:10:00.000Z",
  "updatedAt": "2026-12-24T03:10:00.000Z"
}
```

`04:00Z` is 10:00 in Dhaka (UTC+6). The client converts the form's local time to this ISO string before sending it.

**Output / done looks like:** Tests `organizer creates event (201)`, `attendee cannot create event (403)`, `no cookie cannot create event (401)`, `organizer lists only own events` pass.

### T03.02.03 — `PATCH /api/events/:id` with the ownership and seat-edit rules

**Goal:** Only the owner can edit an event. Changing `totalSeats` keeps the seat numbers consistent.

**Depends on:** T03.02.02.

**The story:** Nusrat moves the event to a bigger hall and raises the seats from 100 to 150. Later in E04, after Tanvir has booked 2 seats, she tries to cut the seats to 1. That must fail, because 2 seats are already sold.

**Technical depth:**

Middleware chain: `verifyToken` → `verifyOrganizer` → `validate(eventIdParamsSchema, 'params')` → `validate(updateEventSchema, 'body')`.

Steps the handler must take, in order:

1. Load the event by id. If none, return `404 {"error":"Event not found"}`.
2. If `event.organizer_id !== req.user.id`, return `403 {"error":"You can only change your own events"}`. This is the ownership check (R3.2). The admin fails at the `verifyOrganizer` step before this, so editing is owner only (ADR-E03-5).
3. If the body has no `totalSeats`, update the given fields and return `200` with the event.
4. If the body has `totalSeats`, apply the **seat-edit rule** inside one transaction:
   - seats sold = `total_seats − available_seats` (seats held by PENDING bookings count as sold from E04 on, because they are already subtracted from `available_seats`)
   - if new `totalSeats` < seats sold, return `409 {"error":"Total seats cannot be less than seats already sold"}`
   - otherwise set `total_seats = new value` and change `available_seats` by the same amount: `available_seats + (new − old)`.

Why a transaction, and why the update must be relative. The new `available_seats` must be computed from the value in the database at the moment of the update, not from a value read a moment earlier. In E04, a booking can decrement `available_seats` between our read and our write. If we wrote an absolute number we computed before that, we would erase the booking's decrement and sell a seat twice. So the update uses `available_seats = available_seats + delta`, with a condition that `total_seats − available_seats` is still not larger than the new total. If 0 rows match, we return the 409. The CHECK constraint from T03.01.02 catches anything this misses.

Running example, in numbers:

| Moment | `total_seats` | `available_seats` | Seats sold | Request | Result |
|---|---|---|---|---|---|
| After create | 100 | 100 | 0 | `totalSeats: 150` | `200`; now 150 / 150 |
| After Tanvir books 2 (E04) | 150 | 148 | 2 | `totalSeats: 1` | `409`; unchanged |
| Same | 150 | 148 | 2 | `totalSeats: 100` | `200`; now 100 / 98 |

**Output / done looks like:** Tests `owner edits title (200)`, `other organizer cannot edit (403)`, `attendee cannot edit (403)`, `unknown id (404)`, `raising totalSeats raises availableSeats by the same amount`, `totalSeats below sold seats (409)` pass. The sold-seats test sets `available_seats` directly in the test database, because bookings do not exist until E04.

### T03.02.04 — `DELETE /api/events/:id` for the owner or the admin

**Goal:** The owner organizer or the admin can delete an event. Everyone else gets `403`.

**Depends on:** T03.02.03.

**The story:** Nusrat publishes a test event by mistake and deletes it. The admin removes a spam event from another organizer.

**Technical depth:**

Middleware chain: `verifyToken` → `verifyRole('ORGANIZER', 'ADMIN')` → `validate(eventIdParamsSchema, 'params')`.

Steps:

1. Load the event. If none, return `404 {"error":"Event not found"}`.
2. If the user is an `ORGANIZER` and not the owner, return `403 {"error":"You can only change your own events"}`. An `ADMIN` skips this check (ADR-E03-5).
3. **Bookings rule (placeholder until E04):** if any booking with status `PENDING`, `PAID` or `COMPLETED` exists for this event, return `409 {"error":"This event has bookings and cannot be deleted"}`. In E03 there is no `bookings` table, so this step is written as a comment and a skipped test named `delete with bookings returns 409`. E04 adds the check and enables the test (section 5).
4. Delete the event and return `204 No Content` (a success status with an empty body).

Why `409` and not deleting the bookings along with the event: Tanvir paid real money (in test mode) for his tickets. Silently deleting his booking would lose the record of that payment. Refunds are out of scope, so we refuse the delete.

**Output / done looks like:** Tests `owner deletes event (204)`, `other organizer cannot delete (403)`, `admin deletes any event (204)`, `attendee cannot delete (403)` pass. The `delete with bookings returns 409` test is listed as skipped in the test output.

### Acceptance criteria — F03.02

| AC ID | What must be true | How we prove it |
|---|---|---|
| AC03.02.01 | An organizer can create, read (own list), update and delete events through the API (R3.1, events part). | Tests in T03.02.02–04 pass in CI. Request and response of each call made with `curl` as Nusrat saved to `evidence/E03/AC03.02.01/run-01/` with the commit ID and date. |
| AC03.02.02 | Invalid input is rejected by the server with `400` and a `details` list, and unknown fields such as `organizerId` are rejected (R3.4, server part). | Tests in T03.02.01 pass. One `curl` with `totalSeats: -5` and its `400` response saved to `evidence/E03/AC03.02.02/run-01/`. |
| AC03.02.03 | Only the owner can edit an event, and only the owner or an admin can delete one, even with a valid token. The server checks this (R3.2). | Ownership matrix test (owner / other organizer / attendee / admin / no cookie × PATCH / DELETE) passes. Test output saved to `evidence/E03/AC03.02.03/run-01/`. |
| AC03.02.04 | Changing `totalSeats` keeps `available_seats` consistent, and lowering it below sold seats returns `409`. | Tests `raising totalSeats…` and `totalSeats below sold seats (409)` pass; output saved to `evidence/E03/AC03.02.04/run-01/`. |

**Self-test:** Log in as a second organizer in another browser and try to edit Nusrat's event by calling `PATCH /api/events/<id>` from the browser console with `fetch`. You must get `403`.

---

## 10. F03.03 — Public listing API with search, filter, sort and pagination

**Sprint:** S2

**The story:** Events exist, but no public route returns them. After this feature, anyone, even without logging in, can ask the server for upcoming events matching "tech", in category `TECH`, between two dates and prices, sorted by price, one page at a time. The browser never downloads the whole table (R3.3).

**User story:** "As an attendee, I want to search, filter and sort upcoming events, so that I can quickly find one I want to attend."

**Feature goal:** `GET /api/events` with validated query parameters and a paged response, and `GET /api/events/:id`.

**Done looks like:** The example request in T03.03.03 returns the example response shape, and every invalid parameter returns `400`.

### T03.03.01 — Query schema

**Goal:** `src/validation/event.schema.js` also exports `listEventsQuerySchema`, and the listing route validates its query with it.

**Depends on:** T03.02.01.

**The story:** A request like `?limit=100000` would make the server read and send every event. A request like `?sort=hack` has no meaning. Both must be stopped before the database is queried.

**Technical depth:** Query string values always arrive as text, so numbers and dates are converted (Zod `coerce`) before they are checked.

| Parameter | Type and rule | Default |
|---|---|---|
| `search` | string, trimmed, 1–100 characters; ignored if empty | none |
| `category` | one of the `EventCategory` values | none |
| `city` | string, trimmed, 1–60; exact match, case-insensitive | none |
| `minPrice` | integer ≥ 0, in minor units | none |
| `maxPrice` | integer ≥ 0, in minor units; must be ≥ `minPrice` if both are given | none |
| `from` | ISO date or date-time; events starting at or after it | none |
| `to` | ISO date or date-time; events starting at or before it; must be ≥ `from` | none |
| `sort` | `date_asc` \| `date_desc` \| `price_asc` \| `price_desc` \| `newest` | `date_asc` |
| `page` | integer ≥ 1 | `1` |
| `limit` | integer 1–50 | `9` |

The default `limit` is 9, because the listing grid is 3 columns wide on desktop: 9 cards make 3 full rows. Any other parameter name is ignored, not rejected, because browsers and tools sometimes add their own (for example tracking parameters). An unknown **value** for a known parameter, such as `sort=cheapest`, is a `400`.

**Output / done looks like:**

```bash
curl -i "https://<client-host>/api/events?sort=cheapest"
# HTTP/2 400
# {"error":"Validation failed","details":[{"field":"sort","message":"Invalid enum value. Expected 'date_asc' | 'date_desc' | 'price_asc' | 'price_desc' | 'newest', received 'cheapest'"}]}
```

The exact wording of Zod's message depends on the Zod version (**to be verified** at install). The `field` value is the part tests check.

### T03.03.02 — Building the filter: upcoming events, search and filters

**Goal:** The handler turns the validated query into one Prisma `where` condition.

**Depends on:** T03.03.01.

**The story:** Tanvir types "tech" and picks `TECH`. He must see Dhaka Tech Fest 2026, and not past events or music events.

**Technical depth:** Every condition below is combined with AND. Search is one OR group inside it.

| Condition | Always or when given | Database meaning |
|---|---|---|
| Upcoming only | always | `starts_at > now()` |
| `search` | when given | `title ILIKE '%term%' OR venue ILIKE '%term%' OR city ILIKE '%term%'` (ADR-E03-4) |
| `category` | when given | `category = 'TECH'` |
| `city` | when given | `city` equals the value, ignoring case |
| `minPrice` / `maxPrice` | when given | `price_minor >= minPrice` / `price_minor <= maxPrice` |
| `from` / `to` | when given | `starts_at >= from` / `starts_at <= to` |

Prisma sends the search term as a query parameter, never pasted into the SQL text. That is what stops SQL injection. SQL injection is an attack where text typed by a user is run as part of a SQL command, for example a search for `'; DROP TABLE events; --`. With parameters, that text is only ever compared as a string.

The `%` and `_` characters have special meaning inside `LIKE` patterns: `%` matches any text and `_` matches one character. A search for `%` would match every event. That is harmless here, because the listing is public and paged anyway. So we do not escape them. Noted as a known limitation.

**Output / done looks like:** Tests `search matches title case-insensitively` ("TECH" finds "Dhaka Tech Fest 2026"), `search matches city`, `category filter excludes other categories`, `past events are never listed`, `price range filter` pass.

### T03.03.03 — Sort and pagination

**Goal:** Results come back in the requested order, one page at a time, with the total count.

**Depends on:** T03.03.02.

**The story:** There are 20 upcoming events. Tanvir sorts by price, cheapest first, and opens page 2.

**Technical depth:**

| `sort` value | Order by |
|---|---|
| `date_asc` | `starts_at` ascending, then `id` |
| `date_desc` | `starts_at` descending, then `id` |
| `price_asc` | `price_minor` ascending, then `starts_at` ascending, then `id` |
| `price_desc` | `price_minor` descending, then `starts_at` ascending, then `id` |
| `newest` | `created_at` descending, then `id` |

The last `id` tiebreaker matters for offset pagination. Without it, two events with the same price can swap places between page 1 and page 2. The database does not promise any order for rows that are equal on the sort column, so one event could appear on both pages and another on neither.

Pagination: `skip = (page − 1) × limit`, `take = limit`. The handler runs two queries in one Prisma `$transaction`: `findMany` with `where`, `orderBy`, `skip`, `take`, and `count` with the same `where`. Using one transaction means the count and the rows describe the same moment. Then `totalPages = ceil(total / limit)`. A `page` beyond `totalPages` is not an error. It returns `items: []` with the real `total`, so the client can show "No events on this page".

Example request and response:

```http
GET /api/events?search=tech&category=TECH&sort=price_asc&page=1&limit=9
```

```json
200 OK
{
  "items": [
    {
      "id": "6f1c2a9e-4b7d-4c1e-9a55-2d8e0f3b7c11",
      "title": "Dhaka Tech Fest 2026",
      "category": "TECH",
      "venue": "ICCB",
      "city": "Dhaka",
      "startsAt": "2027-01-15T04:00:00.000Z",
      "totalSeats": 100,
      "availableSeats": 100,
      "priceMinor": 50000,
      "imageUrl": null,
      "organizer": { "id": "<Nusrat's user id>", "name": "Nusrat" }
    }
  ],
  "total": 1,
  "page": 1,
  "limit": 9,
  "totalPages": 1
}
```

The list items leave out `description` to keep each page small. The organizer's email is never included in public responses. Only `id` and `name` are sent.

**Output / done looks like:** Tests `sort price_asc orders by price`, `page 2 skips the first limit rows`, `no event appears on two pages with equal prices`, `limit above 50 returns 400`, `page beyond totalPages returns empty items` pass.

### T03.03.04 — `GET /api/events/:id`

**Goal:** Anyone can read one event with its full description.

**Depends on:** T03.03.01.

**The story:** Tanvir clicks the Dhaka Tech Fest 2026 card and needs the full description and seats left.

**Technical depth:** Public route with `validate(eventIdParamsSchema, 'params')`. It returns every field from the create response plus `organizer: { id, name }`. Unknown id or a malformed id → `404 {"error":"Event not found"}`. Past events are still returned here, unlike the listing, so an old link or a booking in history (E05) can still open its event. The details page shows "This event has ended" for them.

**Output / done looks like:** Tests `get one event (200)`, `unknown id (404)`, `malformed id (404)` pass.

### Acceptance criteria — F03.03

| AC ID | What must be true | How we prove it |
|---|---|---|
| AC03.03.01 | The listing supports search, filter, sort and pagination, done by the server, and returns `items`, `total`, `page`, `limit`, `totalPages` (R3.3). | Tests in T03.03.02–03 pass in CI. The example request in T03.03.03 sent to the live server, with its response, saved to `evidence/E03/AC03.03.01/run-01/`. |
| AC03.03.02 | Invalid query values (`sort=cheapest`, `limit=51`, `page=0`, `minPrice` greater than `maxPrice`) return `400` with a `details` entry naming the field (R3.4, server part). | Test `invalid listing query returns 400 for each bad parameter` passes; output saved to `evidence/E03/AC03.03.02/run-01/`. |
| AC03.03.03 | Past events never appear in the listing, but `GET /api/events/:id` still returns them. | Tests `past events are never listed` and `get one past event (200)` pass. |
| AC03.03.04 | No item appears on two pages when sort values are equal. | Test `no event appears on two pages with equal prices` (12 events, all at 50000, limit 5, pages 1–3) passes; output saved to `evidence/E03/AC03.03.04/run-01/`. |

**Self-test:** In the browser's address bar, open `<client-host>/api/events?search=dhaka&sort=price_desc&limit=2&page=1`, then `page=2`. Check that no event id is the same on both pages.

---

## 11. F03.04 — Listing page and details page

**Sprint:** S2

**The story:** The API works, but the home page still shows only the health line. After this feature, `/` shows event cards with a search box, filters, a sort menu and page buttons. Every choice is written into the URL. Clicking a card opens `/events/[id]` with the full description and seats left.

**User story:** "As an attendee, I want to browse and search events on the home page and open one to see its details, so that I can decide what to book."

**Feature goal:** A public listing page that reads its state from the URL and calls `GET /api/events`, and a public details page.

**Done looks like:** `/?search=tech&category=TECH` on the live site shows Dhaka Tech Fest 2026. Reloading that URL shows the same result. Back and Forward move between filter states.

### T03.04.01 — Listing page with filters in the URL

**Goal:** `src/app/page.js` lists events and keeps all filters in the query string (ADR-E03-3).

**Depends on:** F03.03 merged and deployed.

**The story:** Tanvir types "tech", picks `TECH` and sorts by price. He sends the URL to Rima, and she sees the same list.

**Technical depth:**

- **The URL is the only source of truth.** The page reads `search`, `category`, `city`, `minPrice`, `maxPrice`, `from`, `to`, `sort` and `page` from the URL. It sends exactly those to `GET /api/events`. Changing a control writes a new URL with `router.push` (Back works). The data is then fetched again.
- **Search box:** debounced by 400 ms. Each new search resets `page` to 1, because page 3 of the old results may not exist in the new ones.
- **Filters:** category dropdown (`All` plus the six categories), city text box, price range in BDT (the page converts BDT to minor units by multiplying by 100 before putting them in the URL), date range, sort dropdown with labels "Date (soonest)", "Date (latest)", "Price (low to high)", "Price (high to low)", "Newest".
- **Cards:** title, category, venue and city, date in Dhaka time, price formatted as `৳500` (`Intl.NumberFormat` with currency `BDT`; the exact symbol output is **to be verified** in the browser), and "100 seats left" (or "Sold out" when `availableSeats` is 0).
- **Pagination:** "Previous" and "Next" buttons, and "Page 1 of 3". Previous is disabled on page 1, Next on the last page.
- **States** (R5.1 polish comes in E06, but each state exists now): loading (`Loading events…`), empty (`No events match your search` with a "Clear filters" button), error (`Could not load events` with a "Try again" button).
- The health line from E00 moves into the footer (section 5).

**Output / done looks like:** On the live site, typing "tech" changes the URL to `/?search=tech` after a short pause, and only one request appears in the Network tab, not one per letter. Reloading keeps the results.

### T03.04.02 — Details page `/events/[id]`

**Goal:** A dynamic route shows one event's full details.

**Depends on:** T03.04.01, T03.03.04.

**The story:** Tanvir opens Dhaka Tech Fest 2026 and reads the description. He sees "100 seats left · ৳500 per ticket" and a "Book tickets" button.

**Technical depth:** The page reads `params.id` and calls `GET /api/events/:id`. It shows the title, category, description, venue, city, date and time in Dhaka time, price, seats left, and the organizer's name.

- On a `404`, it shows "Event not found" with a link back to `/`.
- For past events, it shows "This event has ended".
- The "Book tickets" button is **disabled** in E03, with the text "Booking opens soon" (section 5). E04 makes it work.
- This page is public. It is not in the private-route list from E01 (`/dashboard/*`, `/checkout/*`, `/bookings/*`).

**Output / done looks like:** Opening `/events/6f1c2a9e-…` on the live site shows the event. Opening `/events/00000000-0000-0000-0000-000000000000` shows "Event not found", not a crash.

### Acceptance criteria — F03.04

| AC ID | What must be true | How we prove it |
|---|---|---|
| AC03.04.01 | The main listing page sends search, filter, sort and page to the server and shows only what the server returns (R3.3). | Screenshot of the live page with `?search=tech&category=TECH&sort=price_asc` and its Network tab request, saved to `evidence/E03/AC03.04.01/run-01/`. |
| AC03.04.02 | Filters are kept in the URL: reload keeps them, Back restores the previous state, and a shared URL shows the same list. | Short screen recording or three screenshots (before, after filter, after Back) saved to `evidence/E03/AC03.04.02/run-01/`. |
| AC03.04.03 | Typing in the search box sends one request after the user stops typing, not one per key. | Network tab screenshot after typing "tech" saved to `evidence/E03/AC03.04.03/run-01/`. |
| AC03.04.04 | The details page shows the event, and an unknown id shows "Event not found". | Two screenshots saved to `evidence/E03/AC03.04.04/run-01/`. |

**Self-test:** Set filters so that nothing matches (for example `minPrice` 1,000,000 BDT). Check that the empty-state text and the "Clear filters" button appear, and that the button brings back the full list.

---

## 12. F03.05 — Organizer "My events" pages with forms and client validation

**Sprint:** S2

**The story:** Nusrat can create events only with `curl`. After this feature, she clicks "My events" in her dashboard and sees a table of her events. She creates a new one with a form, edits it, or deletes it after a confirmation. The form shows mistakes under each field before anything is sent.

**User story:** "As an organizer, I want to manage my events from my dashboard with clear form errors, so that I do not need technical tools to publish an event."

**Feature goal:** Three organizer pages, `/dashboard/organizer/events`, `/dashboard/organizer/events/new` and `/dashboard/organizer/events/[id]/edit`, using the client copy of the Zod schema.

**Done looks like:** Nusrat creates, edits and deletes an event on the live site without using any other tool.

### T03.05.01 — "My events" table page

**Goal:** `/dashboard/organizer/events` lists the organizer's events from `GET /api/organizer/events`.

**Depends on:** T03.02.02, E02 (dashboard shell, organizer menu, role guard).

**The story:** The "My events" menu item from E02 now opens a real page.

**Technical depth:** Columns: title, date (Dhaka time), city, seats (`available / total`, for example `100 / 100`), price, and actions (View, Edit, Delete).

- Past events are shown with an "Ended" label.
- On small screens, the table becomes stacked cards. Full responsive checks are in E06.
- States: loading, empty ("You have no events yet" with a "Create event" button), error with "Try again".
- The page is under `/dashboard/*`, so the E01 middleware already requires login, and the E02 role guard already sends non-organizers to their own dashboard.

**Output / done looks like:** Logged in as Nusrat, the page shows Dhaka Tech Fest 2026 with `100 / 100` seats. Logged in as Tanvir, opening the URL redirects to `/dashboard/attendee`.

### T03.05.02 — Client Zod schema and the event form

**Goal:** `src/lib/validation/event.js` holds the client copy of the event schema (ADR-E03-2), and one `EventForm` component uses it for both new and edit.

**Depends on:** T03.02.01 (the rules to copy).

**The story:** Nusrat types a 2-character title and a date in the past. She sees both mistakes at once, before any request.

**Technical depth:**

- The client schema has the same rules as the server's create and update schemas (T03.02.01). The form collects the price in BDT and the date in the browser's local time. Just before sending, it converts BDT × 100 to `priceMinor` and the local date to an ISO string. The schema checks the converted values, so client and server check the same thing.
- On submit, the form runs `safeParse`. If it fails, it shows each message under its field and sends **nothing**. If it passes, it sends the request and disables the submit button until the answer arrives, so a double click does not create two events.
- If the server still returns `400`, the form shows the server's `details` under the same fields. This happens if the two schema copies ever drift (ADR-E03-2). For a `409` (seat-edit rule), it shows the error message above the form.

**Output / done looks like:** With an empty form, clicking "Create" shows an error under every required field, and the Network tab shows no request.

### T03.05.03 — New and edit pages, and the delete button

**Goal:** The organizer can create, edit and delete events from the dashboard.

**Depends on:** T03.05.01, T03.05.02, T03.02.03, T03.02.04.

**The story:** Nusrat creates Dhaka Tech Fest 2026, raises its seats from 100 to 150, and deletes a test event she made by mistake.

**Technical depth:**

| Page or action | Calls | After success |
|---|---|---|
| `/dashboard/organizer/events/new` | `POST /api/events` | Go to `/dashboard/organizer/events`; show "Event created" |
| `/dashboard/organizer/events/[id]/edit` | Loads with `GET /api/events/:id`, saves with `PATCH /api/events/:id`, sending only changed fields | Go back to the list; show "Event updated" |
| Delete button in the list | A confirmation dialog ("Delete Dhaka Tech Fest 2026? This cannot be undone."), then `DELETE /api/events/:id` | Remove the row; show "Event deleted" |

- On the edit page, if the event belongs to someone else, the server's `403` is shown as "You can only change your own events". The page does not try to hide the form beforehand: the server decides (R3.2).
- A `409` on delete (from E04 on) is shown as the server's message.

**Output / done looks like:** On the live site, logged in as Nusrat, all three actions work and the listing on `/` reflects each change after a reload.

### Acceptance criteria — F03.05

| AC ID | What must be true | How we prove it |
|---|---|---|
| AC03.05.01 | An organizer can create, read, update and delete their events from the dashboard (R3.1, events part). | Screen recording or screenshots of create → edit → delete on the live site, saved to `evidence/E03/AC03.05.01/run-01/`. |
| AC03.05.02 | The form validates on the client and sends nothing when input is invalid. The same bad inputs sent with `curl` are rejected by the server (R3.4). | The same five bad inputs (title of 2 characters, description of 5, past date, 0 seats, price 0) tried in the form (screenshot, no request in the Network tab) and with `curl` (`400` responses), saved to `evidence/E03/AC03.05.02/run-01/`. |
| AC03.05.03 | Editing another organizer's event from the UI shows the server's `403` message (R3.2). | Screenshot, logged in as a second organizer opening Nusrat's edit URL and saving, saved to `evidence/E03/AC03.05.03/run-01/`. |

**Self-test:** Double-click "Create" quickly on a valid form, then check "My events" and confirm that only one event was created.

---

## 13. Epic exit checklist

- [ ] All ACs from AC03.01.01 to AC03.05.03 pass, with evidence saved
- [ ] ADR-E03-1 to ADR-E03-5 written in `docs/adr/`
- [ ] CI green on `main` in both repos, with the new migration applied by `prisma migrate deploy`
- [ ] The migration has run on Neon, and the live server lists events
- [ ] The README "Features" draft lists events CRUD and the listing filters (the full README is E06)
- [ ] Placeholders in section 5 are still accurate, including the skipped `delete with bookings returns 409` test
- [ ] Demo works: as Nusrat, create Dhaka Tech Fest 2026 on the live site; as a visitor, find it with `?search=tech&category=TECH`
- [ ] `epic/E03-events` deleted in both repos, after its last PR merges

---

## 14. What the next epic picks up

After E03, Tanvir can find Dhaka Tech Fest 2026, read its details and see "100 seats left · ৳500 per ticket". But the "Book tickets" button is disabled. There is no `bookings` table, so seats never go down. Nothing stops two people from buying the last seat, and there is no payment. Nusrat can also delete an event that people have paid for, because the bookings check has nothing to check yet.

**E04 — [E04-booking-and-payment.md](E04-booking-and-payment.md)** fixes this. It adds:

- the `bookings` and `payments` tables;
- the seat hold: one conditional update that takes `available_seats` from 100 to 98 when Tanvir books 2, and lets only one of Tanvir and Rima win when 3 seats are left;
- Stripe Checkout, and server-side verification of the payment before the booking becomes `PAID`;
- the status changes (cancel, complete, delete, expiry);
- the working "Book tickets" button on `/events/[id]`.

What E04 reuses from E03:

- the `events` table, its `available_seats` column and the CHECK constraint, which becomes the last safety net for the no-oversell rule;
- the `starts_at > now()` rule: only upcoming events can be booked;
- `GET /api/events/:id` and the details page, which gains the quantity picker;
- `eventIdParamsSchema` and the validation pattern;
- the ownership-check pattern, reused for "only the event's organizer can complete a booking";
- the delete handler's placeholder step, which E04 turns into the real `409` check, enabling the skipped test.
