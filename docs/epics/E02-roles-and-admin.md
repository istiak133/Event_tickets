# E02 — Roles and admin control

| Field | Value |
|---|---|
| Epic ID | E02 |
| Owner | Both repos: `istiak133/Event_tickets` (client) and `istiak133/Event_tickets-server` (server) |
| Depends on | E01 — [E01-auth-and-jwt.md](E01-auth-and-jwt.md) (users table, auth routes, `token` cookie, `verifyToken`, `verifyRole`, client middleware) |
| Sprint | S1 (23 December 2026, last part) |
| Features | F02.01 Dashboard shell and role routing · F02.02 Admin user management API · F02.03 Admin users page · F02.04 Admin seed |
| Release gate | E03 starts only when the admin account exists on the live site (AC02.04.02) and `verifyAdmin` is proven to block a logged-in organizer (AC02.02.02). |
| Brief items | R1.1, R1.2, R1.4 (and R2.3, exercised on real admin routes) |
| Source documents | `_Web Instructor Trainee.pdf`, `epic-writing-rules.md`, [README.md](README.md) (the epic index) |
| Branch | `epic/E02-roles-admin` in both repos |

---

## 1. The story so far

After E01, people can sign up and log in. Nusrat registered as an organizer with `nusrat@eventtickets.test`. Tanvir registered as an attendee with `tanvir@eventtickets.test`. Rima signed in with Google, so she was created as an attendee with no password. Each of them has an httpOnly cookie named `token` that holds a JWT, and `GET /api/auth/me` returns their profile.

What earlier epics have already built:

- **E00:** two repos with protected `main` branches, CI, a live client on Vercel and a live server on Render. The browser reaches the server only through the `/api/*` rewrite.
- **E01:** the `users` table with `role` (`ATTENDEE`, `ORGANIZER`, `ADMIN`) and `is_blocked`, plus email and Google login and the JWT cookie. It also built:
  - `verifyToken`, which loads the user from the database on every request, so the role and blocked flag are always fresh;
  - `verifyRole(...roles)` with the aliases `verifyAdmin`, `verifyOrganizer` and `verifyAttendee`;
  - the client middleware, which sends logged-out visitors from `/dashboard/*` to `/login?redirect=...`.

What is still broken or missing:

- After login, everyone lands on the same `/dashboard` page. Nusrat and Tanvir see the same screen, even though they will do different things.
- There is no admin at all. Registration only allows `ATTENDEE` or `ORGANIZER`, so nobody can manage users.
- `verifyAdmin` exists but protects no real route yet. It was only tested on a dummy router inside the tests.
- If someone misbehaves, nobody can block them, and nobody can fix a wrong role.

---

## 2. What this epic is about

### The problem

The brief asks for 2 to 3 roles with different permissions (R1.1). Each role must land on its own dashboard with its own menu (R1.2). The admin must be able to see all users, change a user's role and block a user (R1.4). Today the roles exist only as a column in the database. Nothing in the app looks or behaves differently per role.

### Why now

Every later epic adds pages to a role's dashboard. E03 adds "My events" for organizers. E04 and E05 add bookings for attendees and payments for the admin. Those pages need a place to live, with a menu and a guard. Building the shell now means each later page is just "add one menu item and one page".

The admin is also needed early for two reasons. First, testing E03 to E05 needs someone who can fix roles and unblock accounts. Second, `verifyAdmin` should be proven on real routes before E03 copies the same pattern for organizers.

### What we will solve

1. One dashboard path per role: `/dashboard/attendee`, `/dashboard/organizer` and `/dashboard/admin`. `/dashboard` sends each user to their own one.
2. A shared dashboard layout with a sidebar whose menu depends on the role.
3. A client guard, so a user who opens another role's dashboard is sent back to their own.
4. Three admin API routes: list users (with search, role filter and pagination), change a role, and block or unblock a user.
5. A rule that the admin cannot change their own role or block themselves.
6. Blocked users are stopped at once: on login, and on their next API call.
7. An admin users page that uses those three routes.
8. A seed script that creates the admin account from environment variables.

### What we will NOT do

| Not in E02 | Done in |
|---|---|
| Events, "My events" pages, event forms | E03 — [E03-events-crud-and-listing.md](E03-events-crud-and-listing.md) |
| Bookings, seats, Stripe | E04 — [E04-booking-and-payment.md](E04-booking-and-payment.md) |
| Real numbers on the overview pages, charts, the admin Events and Payments pages, attendee booking history | E05 — [E05-dashboards-and-history.md](E05-dashboards-and-history.md) |
| Demo users and demo events in the seed, polished mobile menu | E06 — [E06-polish-and-submission.md](E06-polish-and-submission.md) |

---

## 3. Epic goal and what "done" looks like

**Goal:** Each role lands on its own dashboard with its own menu. The admin can find any user, change their role and block or unblock them. The server enforces all of this, even for a user holding a valid token.

**Done looks like:**

1. Nusrat logs in and lands on `/dashboard/organizer`, with the menu Overview, My events, Bookings. Tanvir logs in and lands on `/dashboard/attendee`, with the menu Overview, My bookings.
2. Tanvir types `/dashboard/admin` in the address bar and is sent back to `/dashboard/attendee`.
3. With Nusrat's cookie, `curl` to `GET /api/admin/users` returns `403 {"error":"Forbidden"}`.
4. With the admin's cookie, the same request returns `200` and a list of 4 users.
5. The admin blocks Rima. Rima's next API call returns `403 {"error":"Account blocked"}`, her browser logs her out, and logging in again also returns 403. After the admin unblocks her, she can log in again.
6. The admin tries to change their own role and gets `400 {"error":"You cannot change your own account"}`.
7. `admin@eventtickets.test` can log in on the live site, and no admin password appears anywhere in either repo.

---

## 4. Before you start, learn these

Each concept below only uses ideas from the rows above it, or from E00 and E01.

| Concept | Plain meaning | Needed by |
|---|---|---|
| Permission | One action a user is allowed to do, for example "change another user's role". A role is a named set of permissions. | All tasks |
| Role-based access control (RBAC) | Deciding what a user may do by looking at their role, not at who they are personally. `verifyRole` from E01 is our RBAC check. | T02.02.02 |
| 401 vs 403 | `401 Unauthorized` means "we do not know who you are": no token, or a bad one. `403 Forbidden` means "we know who you are, and you may not do this". A logged-in organizer calling an admin route gets 403, not 401. | T02.02.02 |
| Next.js layout | A `layout.js` file in a folder wraps every page inside that folder. Here `src/app/dashboard/layout.js` holds the sidebar once, and every dashboard page appears inside it. | T02.01.01 |
| Client-side redirect | Sending the browser to another page from JavaScript after the page has loaded, for example with `router.replace('/dashboard/attendee')`. `replace` does not add the wrong page to the history, so the back button does not return to it. | T02.01.02 |
| Client guard | A check in the browser that hides or redirects pages the user should not see. It is only for a better experience. Anyone can change browser code, so the real check is always the server. | T02.01.03 |
| Query string | The part of a URL after `?`, for example `?search=nus&role=ORGANIZER&page=1`. The server reads filters from it. | T02.02.02 |
| Pagination (offset) | Returning a long list in pages. `page=2&limit=10` means "skip the first 10 rows, return the next 10". The response also gives `total` and `totalPages`, so the client can draw page buttons. | T02.02.02 |
| Case-insensitive search | Matching text whatever the letter case, so `nus` finds `Nusrat`. In PostgreSQL this is `ILIKE`; in Prisma it is `contains` with `mode: 'insensitive'`. | T02.02.02 |
| Seed script | A script that puts starting data into a database, for example the first admin. It runs on purpose, by a command, not on every server start. | T02.04.01 |
| Upsert | "Update if it exists, insert if it does not", in one operation. Running an upsert seed twice still leaves exactly one admin. | T02.04.01 |
| Idempotent | An operation is idempotent when doing it twice has the same result as doing it once. The seed is idempotent because it uses upsert. | T02.04.01 |

---

## 5. What is real and what is a placeholder

| Part | What it is in E02 | Becomes real in |
|---|---|---|
| Dashboard layout, sidebar, role routing, client guard | Real | — (kept) |
| Admin users API and users page | Real | — (kept) |
| Overview pages (all three roles) | Placeholder stat cards that show `—` with the label of the number they will hold | E05 (real counts, totals and a chart) |
| Attendee menu item "My bookings" | Links to a page that says "Your bookings will appear here" | E05 (booking history with payment status) |
| Organizer menu item "My events" | Links to a page that says "Your events will appear here" | E03 (list, create, edit, delete) |
| Organizer menu item "Bookings" | Links to a placeholder page | E05 (bookings for own events, check-in) |
| Admin menu items "Events" and "Payments" | Link to placeholder pages | E05 (all events, all payments) |
| Seed script | Creates only the admin account | E06 (adds Nusrat, Tanvir, Rima and demo events) |
| Mobile sidebar | A simple menu button that shows and hides the sidebar | E06 (tested at 375, 768 and 1280 px) |

A placeholder page always says plainly that the content is not built yet. It never shows fake numbers, because a reviewer could mistake fake numbers for real data (R1.3 asks for real data).

---

## 6. Decisions to make (ADRs)

Every choice below is **proposed, decided in an ADR** during this epic.

| ADR ID | Decision | Proposed choice | Main alternative | Why |
|---|---|---|---|---|
| ADR-E02-1 | How dashboards are split per role | One path per role: `/dashboard/attendee`, `/dashboard/organizer`, `/dashboard/admin`. `/dashboard` redirects to the right one. | A single `/dashboard` page that shows different parts based on the role | Separate paths give each role its own menu, pages and data (R1.2), and the URL shows where you are. With a single page, every role's code is mixed in one file, and one mistake can show admin buttons to an attendee. |
| ADR-E02-2 | Where the client checks the role | In the dashboard layout, using the user from `AuthContext` (from `GET /api/auth/me`) | Decoding the JWT inside the Next.js middleware | The middleware would need `JWT_SECRET` on the client host, so the secret would live in two places. The E01 middleware only checks that the cookie exists. The layout guard is enough for the user's experience, and the server is the real check. |
| ADR-E02-3 | How blocking works | The `is_blocked` column, checked by `verifyToken` on every request (built in E01) and by the login routes | A list of banned tokens kept on the server | `verifyToken` already loads the user from the database, so the check costs nothing extra. A banned-token list would need its own storage, and it would miss new tokens from a fresh login. |
| ADR-E02-4 | How the first admin is created | A seed script that reads `ADMIN_EMAIL` and `ADMIN_PASSWORD` from environment variables | "The first person who registers becomes admin" | With the "first person" rule, anyone who finds the live site before us becomes admin. The seed keeps the password out of the code (R2.5). |
| ADR-E02-5 | Protecting the admin's own account | The admin cannot change their own role or block themselves (400) | Allow it, but refuse if it would leave zero admins | The simple rule is easy to test and to explain. It stops the only admin from locking themselves out by one wrong click. |
| ADR-E02-6 | Page size for the user list | `limit` default 10, maximum 50, newest users first | No pagination | We will have few users at first, but the brief expects lists to scale. Using the same `{items,total,page,limit,totalPages}` shape as the events list (E03) means the client can reuse one pagination component. |

---

## 7. Order of work

All of E02 is in sprint S1, after E01 is merged. The work runs in this order:

```
E01 merged (users, auth, verifyToken, verifyRole, client middleware)
   │
   ├──► F02.02 Admin user management API            (server repo)
   │      T02.02.01 → T02.02.02 → T02.02.03 → T02.02.04 → T02.02.05
   │                     │
   │                     ▼
   │    F02.04 Admin seed                            (server repo)
   │      T02.04.01 → T02.04.02 (needs F02.02 merged and deployed)
   │
   └──► F02.01 Dashboard shell and role routing      (client repo)
          T02.01.01 → T02.01.02 → T02.01.03 → T02.01.04
                     │
                     ▼
F02.03 Admin users page                              (client repo)
  T02.03.01 → T02.03.02 → T02.03.03 → T02.03.04
  (needs F02.01 for the layout, F02.02 for the API, F02.04 for an admin to log in as)
```

**Out-of-order note:** F02.04 (seed) is numbered after F02.03 but is built before it. The users page cannot be tried in a browser until an admin account exists to log in with. F02.01 and F02.02 are in different repos and do not depend on each other, so either can come first.

**Pull requests in this epic:**

| Repo | PR | Contains |
|---|---|---|
| Server | `E02 · F02.02 Admin user management API` | T02.02.01–05 |
| Server | `E02 · F02.04 Admin seed` | T02.04.01 (T02.04.02 is a command run after merge, no code) |
| Client | `E02 · F02.01 Dashboard shell and role routing` | T02.01.01–04 |
| Client | `E02 · F02.03 Admin users page` | T02.03.01–04 |

After each merge, update the branch before continuing: `git checkout epic/E02-roles-admin && git pull origin main`.

---

## 8. F02.01 — Dashboard shell and role routing

**Sprint:** S1

**The story:** Today Nusrat and Tanvir both land on one plain `/dashboard` page. After this feature, each role has its own dashboard with its own sidebar menu. Typing another role's dashboard address sends you back to your own.

**User story:** "As a logged-in user, I want to land on a dashboard made for my role, with only the menu items I can use, so that I am not confused by tools that are not mine."

**Feature goal:** A shared dashboard layout with a per-role menu, a role-based redirect from `/dashboard`, and a client guard on every role path.

**Done looks like:** Logging in as each of the three roles shows a different path and a different menu, as in the table in T02.01.01.

### T02.01.01 — Dashboard layout and per-role menu

**Goal:** Every page under `/dashboard` shows a sidebar, and its items depend on the user's role.

**Depends on:** E01 (`AuthContext` gives the current user and role).

**The story:** Before this task, each dashboard page would need its own menu. We write the menu once.

**Technical depth:** `src/app/dashboard/layout.js` renders the sidebar and, next to it, the current page. The menu is a plain data object keyed by role, kept in one file (`src/lib/dashboardMenu.js`). That gives one place to see every role's permissions in the user interface:

| Role | Menu item | Path | Page content in E02 |
|---|---|---|---|
| `ATTENDEE` | Overview | `/dashboard/attendee` | Placeholder stat cards |
| `ATTENDEE` | My bookings | `/dashboard/attendee/bookings` | Placeholder (E05) |
| `ORGANIZER` | Overview | `/dashboard/organizer` | Placeholder stat cards |
| `ORGANIZER` | My events | `/dashboard/organizer/events` | Placeholder (E03) |
| `ORGANIZER` | Bookings | `/dashboard/organizer/bookings` | Placeholder (E05) |
| `ADMIN` | Overview | `/dashboard/admin` | Placeholder stat cards |
| `ADMIN` | Users | `/dashboard/admin/users` | Real (F02.03) |
| `ADMIN` | Events | `/dashboard/admin/events` | Placeholder (E05) |
| `ADMIN` | Payments | `/dashboard/admin/payments` | Placeholder (E05) |

The sidebar also shows the user's name, role and a Log out button. Log out calls `POST /api/auth/logout` from E01, then goes to `/login`. The current menu item is highlighted, based on the current path. On screens narrower than 768 px, the sidebar is hidden behind a menu button. Final responsive checks are in E06.

While `AuthContext` is still loading the user, the layout shows a loading state instead of an empty menu. A menu that appears and then changes looks broken.

**Output / done looks like:** Logged in as Nusrat, the sidebar shows exactly Overview, My events, Bookings, and the name "Nusrat · Organizer".

### T02.01.02 — `/dashboard` redirects by role

**Goal:** Opening `/dashboard` sends each user to their own role path.

**Depends on:** T02.01.01.

**The story:** E01 sends users to `/dashboard` after login when there is no `redirect` value. Now `/dashboard` has to pick the right dashboard.

**Technical depth:** `src/app/dashboard/page.js` waits for the user from `AuthContext`, then calls `router.replace` with the path for the role:

| Role | Target |
|---|---|
| `ATTENDEE` | `/dashboard/attendee` |
| `ORGANIZER` | `/dashboard/organizer` |
| `ADMIN` | `/dashboard/admin` |

`replace` is used, not `push`, so the back button does not loop back to `/dashboard` and redirect again. If `GET /api/auth/me` returns 401 (for example, an expired cookie), the page sends the user to `/login?redirect=/dashboard`.

The E01 "redirect back" rule still wins. If Tanvir was sent to login from `/dashboard/attendee/bookings`, he returns there, not to `/dashboard`.

**Output / done looks like:** Logging in as Tanvir with no `redirect` value ends on `/dashboard/attendee`. Pressing Back goes to `/login`, not to `/dashboard`.

### T02.01.03 — Client role guard

**Goal:** A user who opens another role's dashboard path is redirected to their own.

**Depends on:** T02.01.02.

**The story:** Tanvir can type `/dashboard/admin` by hand. The server already refuses him any admin data, but the page would still show an empty admin screen with errors. The guard sends him home instead.

**Technical depth:** The layout reads the first part of the path after `/dashboard/` (`attendee`, `organizer` or `admin`) and compares it with the user's role. On a mismatch, it calls `router.replace('/dashboard/<own role>')` and renders nothing from the wrong dashboard in the meantime.

This guard is for the user's experience only (ADR-E02-2). Its security value is zero, because anyone can change the JavaScript in their browser. Security comes from `verifyRole` on the server, proven in AC02.02.02.

The guard also handles a role change made by the admin while the user is logged in. When a dashboard request returns `403 {"error":"Forbidden"}`, the client fetches `GET /api/auth/me` again, updates `AuthContext`, and the guard then moves the user to their new dashboard.

**Output / done looks like:** Logged in as Tanvir, opening `/dashboard/admin/users` ends on `/dashboard/attendee`, and the admin menu never flashes on screen.

### T02.01.04 — Placeholder overview and menu pages

**Goal:** Every menu item opens a page. None of them returns 404, and none shows a fake number.

**Depends on:** T02.01.01.

**The story:** A menu link that leads to a "404 Not Found" looks like a bug to a reviewer. A placeholder that says what is coming is honest.

**Technical depth:** Each overview page shows stat cards with the label of the real number and the value `—`:

| Role | Card labels (filled in E05) |
|---|---|
| Attendee | Total bookings · Tickets bought · Total spent · Upcoming events |
| Organizer | Events · Tickets sold · Revenue · Seats remaining |
| Admin | Users · Events · Bookings · Revenue |

The other placeholder pages show one sentence, for example "Your events will appear here." These labels match the stats API contract in E05, so E05 only fills them in.

**Output / done looks like:** Clicking every menu item for all three roles opens a page with no console errors and no 404.

### Acceptance criteria — F02.01

| AC ID | What must be true | How we prove it |
|---|---|---|
| AC02.01.01 | The app has 3 roles, and each lands on its own dashboard path with its own menu after login (R1.1, R1.2). | Log in as the admin, Nusrat and Tanvir. One screenshot each of the landing page with the URL bar and sidebar visible, saved to `evidence/E02/AC02.01.01/run-01/`. |
| AC02.01.02 | Opening another role's dashboard path redirects to the user's own dashboard (R1.2). | As Tanvir, open `/dashboard/organizer` and `/dashboard/admin`. A screen recording or before-and-after screenshots saved to `evidence/E02/AC02.01.02/run-01/`. |
| AC02.01.03 | Every menu item opens a page, with no 404 and no fake numbers. | A checklist of all 9 menu paths with "opens: yes", plus one screenshot per role overview, saved to `evidence/E02/AC02.01.03/run-01/`. |

**Self-test:** Log in as Nusrat, open `/dashboard`, and check that you land on `/dashboard/organizer`. Then press Back and check that you do not bounce between pages.

---

## 9. F02.02 — Admin user management API

**Sprint:** S1

**The story:** `verifyAdmin` exists but guards nothing real. After this feature, three admin routes exist. They are the only way to list users, change a role or block someone, and only an admin can call them, even if another user holds a perfectly valid token.

**User story:** "As the admin, I want to list all users, change their roles and block them, so that I can keep the platform safe and fix mistakes."

**Feature goal:** `GET /api/admin/users`, `PATCH /api/admin/users/:id/role` and `PATCH /api/admin/users/:id/block`, all behind `verifyToken` and `verifyAdmin`, with tests.

**Done looks like:** `npm test` passes the admin test file, including the tests where an organizer and an attendee with valid tokens get 403.

### T02.02.01 — Validation schemas for the admin routes

**Goal:** Every input to the admin routes is checked by a Zod schema before the handler runs.

**Depends on:** E01 (`validate(schema, source)` middleware and the Zod setup).

**The story:** The admin sends a role name and a true or false value. A typo such as `"role":"admin"` (lowercase) must be refused with a clear message, not saved.

**Technical depth:** The schemas live in `src/validation/admin.schema.js`:

| Schema | Source | Rules |
|---|---|---|
| `listUsersQuery` | `query` | `search`: optional text, trimmed, at most 100 characters · `role`: optional, one of `ATTENDEE`, `ORGANIZER`, `ADMIN` · `page`: optional whole number ≥ 1, default 1 · `limit`: optional whole number 1–50, default 10 |
| `userIdParams` | `params` | `id`: a UUID |
| `changeRoleBody` | `body` | `role`: one of `ATTENDEE`, `ORGANIZER`, `ADMIN` |
| `blockBody` | `body` | `isBlocked`: a boolean (`true` or `false`, not the text `"true"`) |

Query values always arrive as text (`page=2` is the text `"2"`), so `page` and `limit` are converted to numbers by the schema before they are checked. A failure returns, through the E01 middleware:

```json
{
  "error": "Validation failed",
  "details": [{ "field": "role", "message": "Invalid enum value. Expected 'ATTENDEE' | 'ORGANIZER' | 'ADMIN'" }]
}
```

The exact wording of Zod's messages depends on the installed version (**to be verified**). The tests check the `field` and the status code, not the message text.

**Output / done looks like:** `PATCH /api/admin/users/<id>/role` with body `{"role":"admin"}` returns `400` with `details[0].field` equal to `role`.

### T02.02.02 — `GET /api/admin/users`: list, search, filter, paginate

**Goal:** The admin can list all users, search by name or email, filter by role, and move through pages.

**Depends on:** T02.02.01.

**The story:** The admin needs to find Rima among all users quickly, without scrolling through everyone.

**Technical depth:** Route chain: `verifyToken → verifyAdmin → validate(listUsersQuery, 'query') → handler`. The order matters:

1. `verifyToken` first, so a request with no cookie gets `401` before anything else.
2. `verifyAdmin` second, so a logged-in organizer gets `403` before any validation or database work.
3. Validation runs last, only for real admins.

This is R2.3 on a real route: Nusrat's token is valid, but her role is `ORGANIZER`, so she is refused.

The handler builds one filter:

- `search` → name contains the text, **or** email contains it, case-insensitive;
- `role` → role equals the value.

It runs two queries with the same filter: one counts the matches, the other fetches one page, sorted by `created_at`, newest first (`skip = (page − 1) × limit`, `take = limit`). Both run inside one `prisma.$transaction`, so the count and the page come from the same moment.

**The response never includes `password_hash` or `google_id`.** The handler picks the fields it returns, instead of removing fields it should not return. A column added later then stays hidden by default.

API contract:

| Request | Response |
|---|---|
| `GET /api/admin/users?search=nus&page=1&limit=10` (admin cookie) | `200` (example below) |
| Same, no cookie | `401` |
| Same, with Nusrat's or Tanvir's cookie | `403 {"error":"Forbidden"}` |
| `GET /api/admin/users?role=OWNER` (admin) | `400`, field `role` |

```json
{
  "items": [
    {
      "id": "3f1c…",
      "name": "Nusrat",
      "email": "nusrat@eventtickets.test",
      "role": "ORGANIZER",
      "isBlocked": false,
      "photoUrl": null,
      "createdAt": "2026-12-23T10:15:00.000Z"
    }
  ],
  "total": 1,
  "page": 1,
  "limit": 10,
  "totalPages": 1
}
```

JSON field names are camelCase (`isBlocked`). They are mapped to snake_case database columns (`is_blocked`) by the Prisma schema from E01.

**Output / done looks like:**

```bash
curl -s -b admin.cookies "http://localhost:3000/api/admin/users?limit=10" | jq '.total'
# 4
curl -s -o /dev/null -w "%{http_code}\n" -b nusrat.cookies "http://localhost:3000/api/admin/users"
# 403
```

The `.cookies` files are saved with `curl -c <file>` while logging in through `POST /api/auth/login`.

### T02.02.03 — `PATCH /api/admin/users/:id/role`

**Goal:** The admin can change any other user's role.

**Depends on:** T02.02.02.

**The story:** Suppose Rima first asked to be an organizer by mistake. She only wants to buy tickets, so the admin sets her role to `ATTENDEE`.

**Technical depth:** Route chain: `verifyToken → verifyAdmin → validate(userIdParams, 'params') → validate(changeRoleBody, 'body') → handler`. The handler:

1. If `:id` equals `req.user.id`, return `400 {"error":"You cannot change your own account"}` (ADR-E02-5).
2. Find the user. If there is none, return `404 {"error":"User not found"}`.
3. Update `role`, and return the updated user in the same shape as the list items.

The change takes effect on the user's **next request**, without a new login. `verifyToken` reads the role from the database, not from the JWT (E01). The role inside the old JWT is now stale, but nothing trusts it.

Demoting an organizer does not delete their events. Once events exist (E03), a demoted organizer simply can no longer edit them, because `verifyOrganizer` refuses. The admin can still delete those events (E03).

**Output / done looks like:**

```bash
curl -s -b admin.cookies -X PATCH -H "Content-Type: application/json" \
  -d '{"role":"ATTENDEE"}' http://localhost:3000/api/admin/users/<rima-id>/role | jq '.role'
# "ATTENDEE"
```

### T02.02.04 — `PATCH /api/admin/users/:id/block` and blocked logins

**Goal:** The admin can block and unblock any other user. A blocked user cannot log in or call any private API.

**Depends on:** T02.02.03.

**The story:** The admin blocks Rima. From her very next click, the server refuses her, even though her cookie is still valid for 7 more days.

**Technical depth:** Route chain: `verifyToken → verifyAdmin → validate(userIdParams, 'params') → validate(blockBody, 'body') → handler`. The handler applies the same self-check (400) and not-found check (404) as T02.02.03, then sets `is_blocked`.

Where blocking is enforced:

| Place | Behaviour | Built in |
|---|---|---|
| `verifyToken` (every private API) | `403 {"error":"Account blocked"}` | E01 |
| `POST /api/auth/google` | `403 {"error":"Account blocked"}` | E01 |
| `POST /api/auth/login` | `403 {"error":"Account blocked"}`, checked **after** the password matches | This task, if E01 did not already add it |

Why the password check comes first on login: if the server answered "Account blocked" before checking the password, anyone could type a list of emails and learn which accounts exist and are blocked. With the order "password first", a wrong password always gets the same `401 {"error":"Invalid email or password"}` as an unknown email.

Blocking does not delete the cookie in Rima's browser. It makes the cookie useless, because every private route checks `is_blocked` again. That is ADR-E02-3.

**Output / done looks like:**

```bash
curl -s -b admin.cookies -X PATCH -H "Content-Type: application/json" \
  -d '{"isBlocked":true}' http://localhost:3000/api/admin/users/<rima-id>/block | jq '.isBlocked'
# true
curl -s -b rima.cookies http://localhost:3000/api/auth/me
# {"error":"Account blocked"}
```

### T02.02.05 — Admin route tests

**Goal:** Every rule in F02.02 is covered by an automated test that runs in CI.

**Depends on:** T02.02.04.

**The story:** These rules protect every user's account. They must not silently break in a later epic.

**Technical depth:** `tests/admin.users.test.js` creates its own users in the test database before the tests: one admin, one organizer, two attendees. It logs each in through `POST /api/auth/login` with Supertest and keeps their cookies. Each test file cleans up its own rows, so tests do not depend on each other's data.

| Test name | Expected |
|---|---|
| `list users without cookie returns 401` | 401 |
| `organizer with valid token gets 403 on admin routes` | 403 on all three routes (R2.3) |
| `attendee with valid token gets 403 on admin routes` | 403 on all three routes (R2.3) |
| `admin lists users with search and role filter` | `search=nus` finds only the organizer; `role=ATTENDEE` returns 2 |
| `list users paginates` | `limit=2&page=2` returns 2 items, `total` 4, `totalPages` 2 |
| `list users never returns password_hash` | no item has `password_hash`, `passwordHash` or `googleId` |
| `invalid role in body returns 400` | 400, `details[0].field` = `role` |
| `admin changes another user's role` | 200, and `GET /api/auth/me` for that user shows the new role |
| `admin cannot change own role or block self` | 400 on both routes |
| `unknown user id returns 404` | 404 |
| `blocked user is refused on next request and on login` | `/api/auth/me` 403 `Account blocked`; login 403 |
| `unblocked user can log in again` | login 200 |

**Output / done looks like:**

```bash
npm test
# ✓ tests/admin.users.test.js (12 tests)
```

The CI check `server-ci` is green on the PR.

### Acceptance criteria — F02.02

| AC ID | What must be true | How we prove it |
|---|---|---|
| AC02.02.01 | The admin can view all users, with search, role filter and pagination (R1.4). | Tests `admin lists users with search and role filter` and `list users paginates` pass. The live `curl` output of `GET /api/admin/users` saved to `evidence/E02/AC02.02.01/run-01/` with the commit ID and date. |
| AC02.02.02 | A logged-in organizer or attendee with a valid token gets 403 on every admin route (R2.3). | Tests `organizer with valid token gets 403 on admin routes` and `attendee with valid token gets 403 on admin routes` pass. The live `curl` output with Nusrat's cookie saved to `evidence/E02/AC02.02.02/run-01/`. |
| AC02.02.03 | The admin can change another user's role, and it applies on that user's next request without a new login (R1.4). | Test `admin changes another user's role` passes; output saved to `evidence/E02/AC02.02.03/run-01/`. |
| AC02.02.04 | The admin can block a user. The blocked user is refused on their next API call and on login, and can log in again after unblocking (R1.4). | Tests `blocked user is refused on next request and on login` and `unblocked user can log in again` pass; output saved to `evidence/E02/AC02.02.04/run-01/`. |
| AC02.02.05 | The admin cannot change their own role or block themselves. | Test `admin cannot change own role or block self` passes. |
| AC02.02.06 | No admin response ever contains a password hash or Google ID. | Test `list users never returns password_hash` passes. |

**Self-test:** Log in as Nusrat with `curl -c nusrat.cookies`, then call `GET /api/admin/users` with `-b nusrat.cookies`. You must see 403, not 200 and not 401.

---

## 10. F02.04 — Admin seed

**Sprint:** S1 (built before F02.03; see section 7)

**The story:** Registration only offers `ATTENDEE` and `ORGANIZER` (E01), so there is no way to become admin. After this feature, one command creates `admin@eventtickets.test`, with its password taken from an environment variable.

**User story:** "As the developer, I want to create the admin account with one safe command, so that the admin exists locally, in CI and on the live site without any password in the code."

**Feature goal:** `npm run seed` upserts the admin from `ADMIN_EMAIL` and `ADMIN_PASSWORD`. It has been run once against the production database.

**Done looks like:** `admin@eventtickets.test` can log in on the live client and lands on `/dashboard/admin`.

### T02.04.01 — Seed script

**Goal:** `prisma/seed.js` creates or updates the admin user, and running it twice is safe.

**Depends on:** T02.02.04 (merged, so the routes exist for testing the admin account).

**The story:** The admin's password must never be in the repo, because the repo is public. It must also be the same on every run, so the README can give reviewers a working admin login (R5.4, in E06).

**Technical depth:**

- New variables in `env.js` and `.env.example`:

  | Variable | Required | Example (fake) | Used by |
  |---|---|---|---|
  | `ADMIN_EMAIL` | only for the seed | `admin@eventtickets.test` | seed |
  | `ADMIN_PASSWORD` | only for the seed | `change-me-123` | seed |

  The server itself does not need them, so `npm start` must not fail without them. Only the seed script stops, with `Missing required environment variable: ADMIN_PASSWORD`.
- The script lowercases the email. It hashes the password with bcryptjs at cost 10, the same as registration (E01). Then it **upserts** by email: if the user exists, it sets `role = ADMIN`, `is_blocked = false` and the new password hash; if not, it creates the user with name `Admin`. The upsert is what makes it idempotent.
- The password must follow the E01 rule (at least 8 characters, with a letter and a digit). The script refuses a weaker one, so the README never advertises a password the login form would reject.
- `package.json` gets `"seed": "node prisma/seed.js"`. Prisma can also run a seed automatically after `migrate reset`. That hook is not used, because we never want the seed to run without being asked.
- The script prints only the email and whether it was created or updated. It never prints the password.

**Output / done looks like:**

```bash
npm run seed
# Admin admin@eventtickets.test created
npm run seed
# Admin admin@eventtickets.test updated
psql "$DATABASE_URL" -c "select count(*) from users where role = 'ADMIN';"
#  count
# -------
#      1
```

### T02.04.02 — Run the seed on production

**Goal:** The admin exists in the Neon production database.

**Depends on:** T02.04.01 merged into `main` and deployed by Render.

**The story:** The live site needs an admin for the reviewers and for testing E03 to E05.

**Technical depth:** Run the seed once against production in one of two ways:

1. Render's shell for the web service, with `ADMIN_EMAIL` and `ADMIN_PASSWORD` set as Render environment variables. Whether the free tier offers a shell is **to be verified**.
2. From the laptop, with the Neon production connection string passed **only for that one command**:

   ```bash
   DATABASE_URL="<neon pooled string>" ADMIN_EMAIL=admin@eventtickets.test ADMIN_PASSWORD=<pw> npm run seed
   ```

   It is never written into `.env`.

The admin password is stored in a password manager. It appears in the README in E06 only because the brief asks for an admin login (R5.4). That password is used only on this test project.

**Output / done looks like:** Logging in as `admin@eventtickets.test` on the live client lands on `/dashboard/admin`.

### Acceptance criteria — F02.04

| AC ID | What must be true | How we prove it |
|---|---|---|
| AC02.04.01 | `npm run seed` creates exactly one admin, and a second run updates it instead of creating another. | The two runs and the `count = 1` query from T02.04.01 saved to `evidence/E02/AC02.04.01/run-01/`. |
| AC02.04.02 | The admin can log in on the live site and lands on `/dashboard/admin` (R1.1, R1.2). | Screenshot of the live URL bar and admin sidebar saved to `evidence/E02/AC02.04.02/run-01/` with the date. |
| AC02.04.03 | No admin password is in either repo's history. | `git log -p --all \| grep -n "ADMIN_PASSWORD="` shows only the fake value in `.env.example`; output saved to `evidence/E02/AC02.04.03/run-01/`. |

**Self-test:** Run `npm run seed` without `ADMIN_PASSWORD` and check that it stops with the "Missing required environment variable" message and changes nothing.

---

## 11. F02.03 — Admin users page

**Sprint:** S1

**The story:** The admin API works, but only through `curl`. After this feature, the admin opens Users in the sidebar, searches for Rima, changes her role from a dropdown and blocks or unblocks her with one button.

**User story:** "As the admin, I want a users page where I can search, change roles and block users, so that I can manage people without technical tools."

**Feature goal:** `/dashboard/admin/users` shows a searchable, filterable, paginated table of users with role and block controls. Blocked users in other browsers are logged out with a clear message.

**Done looks like:** The admin can run the whole Rima scenario from section 3 (items 5 and 6) in the browser, without `curl`.

### T02.03.01 — Users table with search, filter and pages

**Goal:** The page lists users from `GET /api/admin/users`, with a search box, a role filter and page buttons.

**Depends on:** F02.01 (layout), F02.02 (API), F02.04 (an admin to log in as).

**The story:** The admin types `ri` and sees only Rima.

**Technical depth:**

- The search text, role filter and page number are kept in the URL query string, for example `/dashboard/admin/users?search=ri&role=ATTENDEE&page=1`. That way, reloading the page or pressing Back keeps the admin's place.
- The search box waits 400 ms after the last key press before sending a request. This is called a debounce. Without it, typing `rima` would send four requests.
- Changing the search or filter resets `page` to 1. Without that, a search with one result on "page 3" would show an empty page.
- Columns: name (with photo, if any), email, role, status (Active or Blocked), joined date, actions.
- The page shows three states, because R5.1 applies to every page:

  | State | What is shown |
  |---|---|
  | Loading | A loading message or skeleton rows |
  | Empty | "No users match your search." |
  | Error | "Could not load users." with a Retry button |

- On narrow screens, the table scrolls sideways instead of breaking the layout. Final responsive work is in E06.

**Output / done looks like:** With the running example, the page first shows 4 users. Typing `ri` shows 1 row (Rima). Reloading the page keeps `?search=ri`.

### T02.03.02 — Change a role from the table

**Goal:** Each row has a role dropdown. Changing it calls `PATCH /api/admin/users/:id/role` after a confirmation.

**Depends on:** T02.03.01.

**The story:** The admin sets Rima's role from `ORGANIZER` to `ATTENDEE`.

**Technical depth:**

- Choosing a new role opens a confirmation ("Change Rima's role to Attendee?"), because a misclick changes what someone can do.
- While the request runs, that row's controls are disabled, so a double click cannot send two requests.
- On success, the row shows the role returned by the server. The page does not just assume the change worked.
- On error, the dropdown goes back to the old role and shows the server's `error` message.
- The admin's own row shows the role as plain text with no dropdown, matching the server's 400 rule (ADR-E02-5). The server rule is the real protection; the hidden control just avoids a pointless error.

**Output / done looks like:** After the change, reloading the page still shows Rima as Attendee, which proves the change was saved.

### T02.03.03 — Block and unblock from the table

**Goal:** Each row has a Block or Unblock button that calls `PATCH /api/admin/users/:id/block`.

**Depends on:** T02.03.02.

**The story:** The admin blocks Rima, checks that her status shows Blocked, then unblocks her.

**Technical depth:** The flow is the same as T02.03.02: confirm, disable the row while the request runs, show the server's answer, roll back on error. The button sends `{"isBlocked": true}` or `{"isBlocked": false}`. Blocked rows show a visible "Blocked" badge, in text as well as color, so the status does not depend on seeing colors. The admin's own row has no Block button.

**Output / done looks like:** After blocking, the row shows "Blocked" and the button changes to "Unblock". After a reload it still shows "Blocked".

### T02.03.04 — Log out a blocked user with a message

**Goal:** When any API call returns `403 {"error":"Account blocked"}`, the client clears the user and shows "Your account has been blocked."

**Depends on:** T02.02.04, E01 (`AuthContext` and logout).

**The story:** Rima is still on her dashboard when the admin blocks her. Without this task, her next click fails with a vague error.

**Technical depth:** All API calls in the client go through one small fetch helper (from E01, or added here if E01 did not create one). When a response is 403 with the exact error `Account blocked`, the helper:

1. calls `POST /api/auth/logout`, to remove the cookie;
2. clears the user in `AuthContext`;
3. sends the browser to `/login?blocked=1`, where the login page shows "Your account has been blocked. Contact the admin."

A 403 with `{"error":"Forbidden"}` is different: the user is fine but used a page that is not theirs. That case is handled by the role guard (T02.01.03) and never logs anyone out. The difference must be tested, because mixing the two up would log out users who only clicked a wrong link.

**Output / done looks like:** With Rima logged in in a second browser, the admin blocks her. Rima clicks "My bookings" and lands on `/login?blocked=1` with the message.

### Acceptance criteria — F02.03

| AC ID | What must be true | How we prove it |
|---|---|---|
| AC02.03.01 | The admin users page lists all users, with search, role filter and pagination kept in the URL (R1.4). | Screenshots of the full list, a search for `ri`, and the page after reload, saved to `evidence/E02/AC02.03.01/run-01/`. |
| AC02.03.02 | The admin can change a user's role from the page, and the change survives a reload (R1.4). | Screen recording of the Rima role change and the reload, saved to `evidence/E02/AC02.03.02/run-01/`. |
| AC02.03.03 | The admin can block and unblock a user from the page. A blocked user who is logged in elsewhere is logged out with a message on their next action (R1.4). | Two-browser screen recording (admin and Rima), saved to `evidence/E02/AC02.03.03/run-01/`. |
| AC02.03.04 | The users page shows loading, empty and error states. | Three screenshots (slow network setting in DevTools, a search with no match, server stopped), saved to `evidence/E02/AC02.03.04/run-01/`. |

**Self-test:** Search for a name that does not exist. You should see "No users match your search.", not an empty table with no message.

---

## 12. Epic exit checklist

- [ ] All ACs from AC02.01.01 to AC02.04.03 pass, with evidence saved
- [ ] ADR-E02-1 to ADR-E02-6 written in `docs/adr/`
- [ ] CI green on `main` in both repos (`server-ci` and `client-ci`)
- [ ] `.env.example` and the README list `ADMIN_EMAIL` and `ADMIN_PASSWORD` as seed-only variables
- [ ] Placeholders in section 5 are still accurate
- [ ] Demo works on the live site: log in as admin, Nusrat and Tanvir; each lands on their own dashboard; the admin blocks and unblocks Rima
- [ ] Rima is unblocked and is an `ATTENDEE` again (E04's rush case needs her)
- [ ] `epic/E02-roles-admin` deleted in both repos, after its last PR merges

---

## 13. What the next epic picks up

After E02, everyone has a dashboard, but there is nothing to buy. Nusrat's "My events" page still says "Your events will appear here", and the public home page has no events to search. Nusrat still cannot publish "Dhaka Tech Fest 2026".

**E03 — [E03-events-crud-and-listing.md](E03-events-crud-and-listing.md)** fixes this. It adds:

- the `events` table and its migration;
- create, edit and delete of events, with a server-side ownership check (organizers change only their own events);
- the public listing with server-side search, filter, sort and pagination, plus the event details page;
- the organizer's "My events" pages, with forms validated on both the client and the server.

What E03 reuses from E02:

- the dashboard layout and the menu file, where E03 turns the "My events" placeholder into real pages;
- `verifyOrganizer`, used the same way `verifyAdmin` is used here, with tests that a valid attendee token gets 403;
- the `{items,total,page,limit,totalPages}` response shape and the URL-query-string pattern for filters and pages;
- the debounced search box and the loading, empty and error states from the users page;
- the admin account, because E03 lets the admin delete any event;
- the fetch helper's handling of `Account blocked`.
