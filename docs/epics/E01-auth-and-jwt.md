# E01 — Authentication and JWT

| Field | Value |
|---|---|
| Epic ID | E01 |
| Owner | Both repos: `istiak133/Event_tickets-server` (users table, auth API, middleware) and `istiak133/Event_tickets` (login and register pages, private routes) |
| Depends on | E00 — [E00-foundation-and-ci.md](E00-foundation-and-ci.md) |
| Sprint | S1 (23 December 2026, after E00) |
| Features | F01.01 Users table and first migration · F01.02 Email and password registration and login · F01.03 JWT cookie, `verifyToken` and `verifyRole` · F01.04 Google login · F01.05 Client auth and private routes |
| Release gate | E02 does not start until a login on the **live** site survives a reload of `/dashboard` (AC01.03.04). That proves the cookie travels through the rewrite. |
| Brief items | R2.1, R2.2, R2.3, R2.4, R2.5 |
| Source documents | `_Web Instructor Trainee.pdf`, `epic-writing-rules.md`, [README.md](README.md) (the epic index) |

---

## 1. The story so far

E00 built the walking skeleton. Both repos exist, and `main` is protected in both: changes arrive only through a pull request with green CI. A hello-world client runs on Vercel and a server on Render, and they share one Neon PostgreSQL database. The browser calls `/api/*` on the client's own domain, and a Next.js rewrite forwards the call to the server (ADR-E00-5). The live home page shows `Server: ok · Database: up`.

But the system knows nothing about people. Nusrat cannot sign up, so she cannot publish "Dhaka Tech Fest 2026". Tanvir cannot log in, and no page or API is private. The database has no tables at all.

What E01 reuses from E00:

- `src/config/env.js`, for the new variables;
- the one shared Prisma client in `src/lib/prisma.js`;
- the error handler, which never sends a stack trace;
- the `/api/*` rewrite, through which the login cookie will travel;
- both CI workflows;
- the branch and pull request rules.

---

## 2. What this epic is about

### The problem

An event site needs to know who is asking. Nusrat must be the only person who can change her event. Tanvir must be the only person who sees his tickets. Today the server answers every request the same way, because it cannot tell one person from another.

The brief asks for specific things:

- email and password sign-up and login, plus Google login (R2.1);
- a JWT issued by the server, and checked by middleware on every private API (R2.2);
- role-checking middleware that stops a valid token from reaching another role's APIs (R2.3);
- private pages that send a logged-out visitor to login and then back to where they were going (R2.4);
- secrets kept in environment variables, and a written reason for where the token is stored (R2.5).

### Why now

Every later epic depends on knowing who the user is and what role they have. E02 needs roles to pick a dashboard. E03 needs the organizer's ID to mark who owns an event. E04 needs the attendee's ID to own a booking. Authentication must come first.

### What we will solve

1. Create the `users` table, the first database migration, and the migration step in CI and on Render.
2. Let a person register with name, email, password and role (Attendee or Organizer), and log in.
3. Issue a JWT on login, store it in an httpOnly cookie, and check it on every private API with `verifyToken`.
4. Add `verifyRole` and its short forms (`verifyAdmin`, `verifyOrganizer`, `verifyAttendee`), which block the wrong role with 403.
5. Add Google login. The server checks Google's ID token and then issues its **own** JWT.
6. Build the login and register pages, an auth state shared by the whole client, and private routes that redirect to login and back.

### What we will NOT do

| Not in E01 | Done in |
|---|---|
| A different dashboard and menu per role | E02 — [E02-roles-and-admin.md](E02-roles-and-admin.md) |
| An admin user, the admin user list, changing roles, blocking from a page | E02 — [E02-roles-and-admin.md](E02-roles-and-admin.md) |
| Using `verifyOrganizer` and `verifyAttendee` on real routes | E03 (events) and E04 (bookings) |
| Password reset by email, email verification for password accounts | Not planned. Listed as a known limit in the README (E06). |
| Login rate limiting | Not planned. Listed as a known limit in the README (E06). |
| The full README section on token storage | E06 — [E06-polish-and-submission.md](E06-polish-and-submission.md). E01 writes the ADR that the README text comes from. |

---

## 3. Epic goal and what "done" looks like

**Goal:** A person can register, log in with email or Google, and receive a server-issued JWT in an httpOnly cookie. Private pages and private APIs work only when that person is logged in and has the right role.

**Done looks like:**

1. `POST /api/auth/register` with Tanvir's details returns `201` and a user object without any password field.
2. `POST /api/auth/login` with a wrong password returns `401 {"error":"Invalid email or password"}`.
3. After login, the browser's DevTools show a cookie named `token` on the **client's** domain, with HttpOnly ticked.
4. `GET /api/auth/me` returns Tanvir with the cookie, and `401` without it.
5. A test proves that an `ATTENDEE` token calling a route guarded by `verifyAdmin` gets `403 {"error":"Forbidden"}`.
6. Opening `/dashboard` while logged out lands on `/login?redirect=%2Fdashboard`. After logging in, the browser is back on `/dashboard`.
7. "Sign in with Google" on the live site logs a person in, and they get the same kind of `token` cookie.
8. `grep -rn "JWT_SECRET=" --include=*.js .` finds nothing in either repo. The secret is only in `.env` and the host settings.

---

## 4. Before you start, learn these

Each concept below only uses ideas from the rows above it.

| Concept | Plain meaning | Needed by |
|---|---|---|
| Authentication and authorization | Authentication answers "who are you?" (login). Authorization answers "are you allowed to do this?" (role and ownership checks). | F01.02, F01.03 |
| Enum (enumeration) | A column type that accepts only a fixed list of values. `Role` accepts only `ATTENDEE`, `ORGANIZER` or `ADMIN`. | T01.01.01 |
| Unique constraint | A database rule that no two rows may have the same value in a column. `users.email` is unique, so two accounts can never share an email. | T01.01.01 |
| Migration | A versioned SQL file that changes the database structure, such as "create table `users`". Prisma writes it from `schema.prisma` (`prisma migrate dev`) and applies it on other databases (`prisma migrate deploy`). | T01.01.02 |
| Hashing | Turning a value into a fixed-length string that cannot be turned back. We store the hash of a password, never the password. At login we hash the typed password again and compare. | T01.02.02 |
| Salt and cost (bcrypt) | A salt is random data mixed in before hashing, so two people with the same password get different hashes. The cost is how many rounds bcrypt runs. Cost 10 means 2^10 = 1,024 rounds, which makes each guess slow for an attacker. `bcryptjs` is a pure-JavaScript bcrypt. | T01.02.02 |
| Validation schema (Zod) | A description of what valid input looks like, for example "email must be an email, password at least 8 characters". Zod checks input against it and lists every problem. | T01.02.01 |
| Express middleware | A function that runs before a route handler. It can read the request, add data to it (for example `req.user`), stop it with an error, or pass it on with `next()`. | T01.02.01, T01.03.02 |
| JWT (JSON Web Token) | A string in three parts, `header.payload.signature`, each Base64URL-encoded. The payload holds claims such as the user ID. The signature proves the server made the token and nobody changed it. The payload is readable by anyone, so it holds no secrets. | T01.03.01 |
| HS256 and the secret | HS256 is a signing method that uses one secret key to both sign and check. Anyone holding `JWT_SECRET` can make valid tokens, so it lives only in environment variables. | T01.03.01 |
| Token expiry (`exp`) | A claim saying when the token stops being valid. We use 7 days. After that, the user must log in again. | T01.03.01 |
| Cookie | A small named value the server asks the browser to store, with `Set-Cookie`. The browser sends it back automatically on every request to the same domain. | T01.03.01 |
| `httpOnly`, `secure`, `sameSite` | Cookie flags. `httpOnly`: JavaScript in the page cannot read the cookie. `secure`: the cookie is sent only over HTTPS. `sameSite=lax`: the browser does not send it on most requests started by other websites. | T01.03.01 |
| XSS (cross-site scripting) | An attack where someone's script runs inside our page. A script can read `localStorage` but cannot read an httpOnly cookie. | ADR-E01-1 |
| CSRF (cross-site request forgery) | An attack where another website makes the victim's browser send a request to our site, with our cookie attached. `sameSite=lax` and JSON-only request bodies block the common forms of it. | ADR-E01-1 |
| 401 and 403 | `401 Unauthorized` means "we do not know who you are" (no token, or a bad one). `403 Forbidden` means "we know who you are, and you may not do this" (wrong role, blocked, not the owner). | T01.03.02, T01.03.03 |
| OAuth and OpenID Connect ID token | Google's login standard. After the person agrees on Google's screen, Google gives the site an **ID token**: a JWT signed by Google that says who the person is (email, name, a stable Google user ID called `sub`). | F01.04 |
| Audience (`aud`) | The claim in Google's ID token naming which app the token was made for. The server accepts the token only if `aud` equals our `GOOGLE_CLIENT_ID`. Otherwise a token made for another site could log someone in to ours. | T01.04.02 |
| React context | A way to share a value (here: the logged-in user) with every component, without passing it through each component's props. | T01.05.01 |
| Next.js middleware | A file that runs on the server **before** a page is rendered. It can read cookies and redirect. | T01.05.03 |
| Open redirect | A bug where a site redirects to any address given in the URL. An attacker sends `/login?redirect=https://evil.example`, and the victim lands on the attacker's site after a real login. | T01.05.04 |

---

## 5. What is real and what is a placeholder

| Part | What it is in E01 | Becomes real in |
|---|---|---|
| `/dashboard` page | One shared page: "Hello, Tanvir (ATTENDEE)" and a Logout button | E02 (redirect to `/dashboard/attendee`, `/dashboard/organizer` or `/dashboard/admin`, each with its own menu) |
| `verifyRole`, `verifyAdmin`, `verifyOrganizer`, `verifyAttendee` | Real code, but tested only on a router that exists inside the tests | E02 (`verifyAdmin` on the admin routes), E03 (`verifyOrganizer`), E04 (`verifyAttendee`) |
| `is_blocked` check in `verifyToken` and login | Real. The only way to block a user is to set the column by hand (or in a test). | E02 (admin blocks from a page) |
| Admin account | None. Register cannot create one. | E02 (`npm run seed` creates the admin from `ADMIN_EMAIL` and `ADMIN_PASSWORD`) |
| Google ID-token check in tests | `src/services/google.service.js` is replaced by a fake in tests. The real check runs only in the manual live test (AC01.04.02). | Stays this way. Tests cannot get a real Google token. |
| `/bookings/*` and `/checkout/*` in the middleware list | Listed so the protection is in place, but no pages exist yet | E04 (`/bookings/[id]/success`) |
| README section on token storage | ADR-E01-1 holds the reasoning | E06 (README copies it into its own section) |

---

## 6. Decisions to make (ADRs)

Every choice below is **proposed, decided in an ADR** in `docs/adr/` during this epic.

| ADR ID | Decision | Proposed choice | Main alternative | Why |
|---|---|---|---|---|
| ADR-E01-1 | Where the JWT is stored in the browser | httpOnly cookie named `token`, set on the **client's** domain because responses travel through the `/api/*` rewrite | `localStorage`, sent in an `Authorization: Bearer` header | A script injected through XSS can read `localStorage` and steal the token. It cannot read an httpOnly cookie. Next.js middleware can read the cookie on a reload, so private pages render correctly on the live site (R2.4, R5.2). `localStorage` is not visible to the server, so a reload would first render the page and then jump to login. Risk: CSRF. Covered by `sameSite=lax` and by the server reading only JSON bodies. Whether Vercel passes `Set-Cookie` through an external rewrite unchanged is **to be verified** in T01.03.04. If it does not, the fallback is a Next.js Route Handler at `src/app/api/[...path]/route.js` that forwards the request and copies the `Set-Cookie` header itself. |
| ADR-E01-2 | Where `verifyToken` gets the role and blocked flag | Load the user from the database on every private request | Trust the `role` inside the token | If the admin changes a role or blocks someone (E02), the token still says the old role for up to 7 days. Reading the database applies the change on the very next request. Cost: one indexed primary-key lookup per request, which is small at our size. The role stays in the payload only for the client's convenience. |
| ADR-E01-3 | How Google login works | Google Identity Services button (`@react-oauth/google`) gives an ID token. The server checks it with `google-auth-library` and issues our own JWT. | NextAuth (Auth.js) or Firebase Auth | The brief requires that **the server** issues the JWT (R2.2). NextAuth and Firebase create their own sessions, so we would run two login systems side by side. With our approach, Google login ends in exactly the same cookie as password login. |
| ADR-E01-4 | Password hashing | `bcryptjs`, cost 10 | `argon2`, or the native `bcrypt` package | `bcryptjs` is pure JavaScript, so it installs the same way on macOS, GitHub Actions and Render, with no compiler. `argon2` is newer and stronger against GPU attacks, but it needs a native build. Cost 10 takes roughly tens of milliseconds per hash (the exact time on Render is **to be verified**). |
| ADR-E01-5 | Which roles a person can pick at sign-up | `ATTENDEE` or `ORGANIZER`. `ADMIN` only from the seed script (E02). | Everyone starts as `ATTENDEE` and asks to become an organizer | Nusrat must be able to publish events on day one of the demo. Letting anyone pick `ADMIN` would hand out full control. The server rejects `role: "ADMIN"` with 400, even if the client form is bypassed. |
| ADR-E01-6 | Google login when a password account already has the same email | Link it: save the `google_id` on the existing user. Allowed only when Google says `email_verified` is true. | Refuse, and show "use your password" | The person owns that inbox, which Google has confirmed. A second account with the same email would break the unique constraint anyway. |
| ADR-E01-7 | Validation library | Zod, with schemas copied in both repos | Joi on the server and hand-written checks on the client | One library and one style on both sides. The copies are on purpose, because the repos are separate. The server copy is the one that protects the data (R3.4 in E03 builds on this). |

---

## 7. Order of work

All of E01 is in sprint S1, after E00.

```
F01.01 Users table and first migration                 (server)
  T01.01.01 User model ─► T01.01.02 migration ─► T01.01.03 migrate step in CI and Render
      │
      ▼
F01.02 Email and password                               (server)
  T01.02.01 Zod + validate middleware
      │
      ├─► T01.02.02 register
      │
      │   F01.03 (first task pulled forward)
      └─► T01.03.01 sign JWT and set cookie
              │
              ▼
          T01.02.03 login ─► T01.02.04 auth tests
              │
              ▼
F01.03 JWT middleware                                   (server)
  T01.03.02 verifyToken + GET /api/auth/me + logout
  T01.03.03 verifyRole and aliases
      │
      ├──► F01.05 Client auth                           (client)
      │      T01.05.01 AuthContext ─► T01.05.02 login and register pages
      │                ─► T01.05.03 middleware ─► T01.05.04 redirect back ─► T01.05.05 /dashboard placeholder
      │                                │
      │                                ▼
      │                 T01.03.04 live cookie check (needs the client pages deployed)
      ▼
F01.04 Google login
  T01.04.01 Google Cloud client ID ─► T01.04.02 POST /api/auth/google (server)
                                          ─► T01.04.03 Google button (client, needs T01.05.02)
```

**Out-of-order notes:**

- **T01.03.01 before T01.02.03.** Login must issue the cookie, and the code that signs the JWT and sets the cookie lives in T01.03.01. So that task is pulled forward, before login.
- **T01.03.04 after F01.05.** The live cookie check needs real login pages on Vercel.
- **T01.04.03 after T01.05.02.** The Google button sits on the login and register pages.

**Pull requests in this epic** (branch `epic/E01-auth` in both repos):

| Repo | PR | Contains |
|---|---|---|
| Server | `E01 · F01.01 Users table and migration` | T01.01.01–03 |
| Server | `E01 · F01.02 Email and password auth` | T01.02.01–04 and T01.03.01 |
| Server | `E01 · F01.03 Token middleware and role checks` | T01.03.02–03 |
| Server | `E01 · F01.04 Google login API` | T01.04.02 |
| Client | `E01 · F01.05 Login, register and private routes` | T01.05.01–05 |
| Client | `E01 · F01.04 Google sign-in button` | T01.04.03 |

T01.04.01 (Google Cloud console) and T01.03.04 (live check) happen outside the code, so they have no PR. Their evidence is saved under `evidence/E01/`.

---

## 8. F01.01 — Users table and first migration

**Sprint:** S1

**The story:** The Neon database is empty. After this feature, it has a `users` table that can hold Nusrat, Tanvir, Rima and later the admin. Every database (local, CI and production) gets the table through the same migration file.

**User story:** "As the developer, I want one versioned definition of the users table, so that local, CI and production databases always have the same structure."

**Feature goal:** The `User` model and `Role` enum exist, the first migration is committed, and CI and Render apply migrations automatically.

**Done looks like:** In the Neon SQL editor, `\d users` (or `SELECT column_name FROM information_schema.columns WHERE table_name = 'users';`) lists every column below. The `server-ci` check shows a `prisma migrate deploy` step.

### T01.01.01 — `User` model and `Role` enum

**Goal:** `prisma/schema.prisma` describes the `users` table.

**Depends on:** E00 (Prisma connected, T00.02.04).

**The story:** Before anyone can register, the database needs a place for their name, email, password hash and role.

**Technical depth:** The model is named `User` in code and mapped to the table `users` (`@@map("users")`). Columns use snake_case in the database through `@map`, and camelCase in JavaScript.

| Column | Type | Rule | Why |
|---|---|---|---|
| `id` | uuid, primary key, default generated | — | A UUID cannot be guessed. With numbers 1, 2, 3, a visitor could guess other users' IDs. |
| `name` | text | 2–60 characters (checked by Zod) | Shown on dashboards. |
| `email` | text | unique, stored in lowercase | `Tanvir@EventTickets.test` and `tanvir@eventtickets.test` must be one account. We lowercase before saving and before searching. |
| `password_hash` | text, nullable | — | `null` for accounts that only use Google (ADR-E01-6). |
| `google_id` | text, unique, nullable | — | Google's stable user ID (`sub`). Unique, so one Google account maps to one user. |
| `photo_url` | text, nullable | — | Filled from Google's `picture`, if present. |
| `role` | `Role` enum | default `ATTENDEE` | `Role` = `ATTENDEE` \| `ORGANIZER` \| `ADMIN`. |
| `is_blocked` | boolean | default `false` | Checked by `verifyToken` and login. Set by the admin in E02. |
| `created_at`, `updated_at` | timestamptz | set by Prisma | Used for sorting in the admin user list (E02). |

The user object the API sends back (the "public user") is always:

```json
{ "id": "6f1c…", "name": "Tanvir", "email": "tanvir@eventtickets.test", "role": "ATTENDEE", "photoUrl": null }
```

It **never** contains `password_hash`, `google_id` or `is_blocked`. One helper turns a database row into this shape, and every auth route uses it. Then no route can forget to remove the hash.

**Output / done looks like:** `npx prisma validate` prints `The schema at prisma/schema.prisma is valid`.

### T01.01.02 — First migration

**Goal:** A migration folder `prisma/migrations/<timestamp>_create_users/` is committed, and the development database has the table.

**Depends on:** T01.01.01.

**The story:** The schema file describes what we want. The migration is the SQL that makes the database match it.

**Technical depth:** Run `npx prisma migrate dev --name create_users` against the **development** database. Prisma writes `migration.sql` (with `CREATE TYPE "Role" AS ENUM …` and `CREATE TABLE "users" …`) and applies it. The migration folder is committed, so CI and production run exactly the same SQL.

`migrate dev` may reset a database whose history does not match, so it is never run against production. Production only ever runs `migrate deploy`, which applies new migrations and never resets anything.

Neon gives a pooled and a direct connection string (T00.05.01). Which one Prisma's migrate command needs is **to be verified** here. Migrations take a database lock, and poolers can get in the way. If the pooled string fails, Prisma's `directUrl` setting (or its equivalent in the installed Prisma version) points migrations at the direct string. The direct string then becomes a second secret, `DIRECT_URL`.

**Output / done looks like:**

```bash
npx prisma migrate status
# Database schema is up to date!
```

### T01.01.03 — Migration step in CI and on Render

**Goal:** CI and Render both run `npx prisma migrate deploy` before the code runs.

**Depends on:** T01.01.02.

**The story:** The health test passed in E00 without tables. From now on, tests need the `users` table in CI's throwaway database, and the live server needs it in Neon.

**Technical depth:**

| Place | Change |
|---|---|
| `server-ci` workflow | New step `npx prisma migrate deploy` after `npx prisma generate` and before `npm test`. New job environment values `JWT_SECRET=test-secret-at-least-32-characters-long` and `GOOGLE_CLIENT_ID=test-client-id`. Both are fake test values, not secrets. |
| Render build command | `npm ci && npx prisma generate && npx prisma migrate deploy` |

If a migration fails on Render, the build fails and Render keeps the previous version running. The live site never runs new code against an old table structure.

**Output / done looks like:** The PR's `server-ci` log shows `1 migration found in prisma/migrations` and `All migrations have been successfully applied.`

### Acceptance criteria — F01.01

| AC ID | What must be true | How we prove it |
|---|---|---|
| AC01.01.01 | The `users` table has every column in T01.01.01, `email` and `google_id` are unique, and `role` accepts only the three `Role` values. | In the Neon SQL editor, `INSERT INTO users (id, name, email, role, updated_at) VALUES (gen_random_uuid(), 'X', 'x@x.test', 'BOSS', now());` fails with `invalid input value for enum "Role"`. Output saved to `evidence/E01/AC01.01.01/run-01/`. |
| AC01.01.02 | CI and Render apply migrations automatically. | The `server-ci` log lines and the Render deploy log lines from T01.01.03 saved to `evidence/E01/AC01.01.02/run-01/` with the commit ID. |

**Self-test:** Run `npx prisma studio`, open the `users` table, and check the column names match the table in T01.01.01.

---

## 9. F01.02 — Email and password registration and login

**Sprint:** S1

**The story:** The `users` table exists but is empty, and there is no way to fill it. After this feature, Nusrat registers as an organizer, Tanvir registers as an attendee, and both can log in. Bad input gets clear field errors, and a wrong password gets the same message as an unknown email.

**User story:** "As a visitor, I want to create an account with my email and a password and log in with them, so that the site knows who I am."

**Feature goal:** `POST /api/auth/register` and `POST /api/auth/login` work, validate their input on the server, and never store or return a plain password.

**Done looks like:** The register and login `curl` commands below give the shown output, and `npm test` passes the auth tests.

### T01.02.01 — Zod and the `validate` middleware

**Goal:** A reusable middleware checks `req.body`, `req.query` or `req.params` against a Zod schema and stops bad input with 400.

**Depends on:** E00.

**The story:** Register and login need input checks now. Events (E03) and bookings (E04) need the same later. One middleware gives every route the same error shape.

**Technical depth:** `validate(schema, source)` takes a Zod schema and one of `body`, `query` or `params`. On success it **replaces** that part of the request with Zod's parsed result. The result is trimmed and has the right types, and any unknown fields are dropped, so handlers never see them. On failure it sends:

```json
{
  "error": "Validation failed",
  "details": [
    { "field": "email", "message": "Enter a valid email" },
    { "field": "password", "message": "Password must be at least 8 characters" }
  ]
}
```

with status `400`. All problems are listed at once, not just the first, so the form can mark every bad field.

Schemas live in `src/validation/auth.schema.js`:

| Schema | Fields |
|---|---|
| `registerSchema` | `name`: trimmed, 2–60 characters · `email`: valid email, trimmed, lowercased · `password`: 8–72 characters, at least one letter and one digit · `role`: `ATTENDEE` or `ORGANIZER` only |
| `loginSchema` | `email`: valid email, lowercased · `password`: 1–72 characters (no strength rule at login, so old passwords still work if the rule changes later) |

The 72 limit exists because bcrypt ignores every byte after the 72nd. Without it, two different long passwords that share the first 72 bytes would both match.

**Output / done looks like:** A unit test sends `{"email":"nope"}` through `validate(registerSchema, "body")` and gets 400 with four `details` entries (name, email, password, role).

### T01.02.02 — Register

**Goal:** `POST /api/auth/register` creates a user with a hashed password, logs them in, and returns `201` with the public user.

**Depends on:** T01.02.01, T01.01.02, T01.03.01 (to set the cookie).

**The story:** Nusrat fills in her name, `nusrat@eventtickets.test`, a password and "Organizer".

**Technical depth:** Steps the handler must take:

1. Input has already passed `registerSchema`. A `role` of `ADMIN` was already refused with 400 (ADR-E01-5).
2. Look up the lowercased email. If a user exists, return `409 {"error":"Email already registered"}`.
3. Hash the password with `bcryptjs`, cost 10 (ADR-E01-4).
4. Insert the user. If two registrations for the same email arrive at the same moment, both pass step 2, and the unique constraint rejects the second insert. Prisma reports this as error code `P2002`, and the handler turns it into the same 409. The database is the final guard; step 2 only gives a quicker answer.
5. Sign a JWT and set the `token` cookie (T01.03.01), so the person is logged in right after sign-up.
6. Return `201` with the public user.

API contract:

| Request | Success | Failures |
|---|---|---|
| `POST /api/auth/register` `{"name","email","password","role"}` | `201` public user + `Set-Cookie: token=…` | `400` validation · `409` email taken |

**Output / done looks like:**

```bash
curl -i -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"name":"Nusrat","email":"Nusrat@EventTickets.test","password":"Nusrat123","role":"ORGANIZER"}'
# HTTP/1.1 201 Created
# Set-Cookie: token=eyJ…; Max-Age=604800; Path=/; HttpOnly; SameSite=Lax
# {"id":"…","name":"Nusrat","email":"nusrat@eventtickets.test","role":"ORGANIZER","photoUrl":null}
```

The email comes back lowercased. In the database, `password_hash` starts with `$2a$10$` (or `$2b$10$`): the bcrypt version and the cost.

### T01.02.03 — Login

**Goal:** `POST /api/auth/login` checks email and password and sets the `token` cookie.

**Depends on:** T01.02.02, T01.03.01.

**The story:** Tanvir registered yesterday and comes back to buy tickets.

**Technical depth:** Steps:

1. Find the user by lowercased email.
2. If there is no user, or the user has no `password_hash` (a Google-only account), or `bcrypt.compare` says the password does not match, return `401 {"error":"Invalid email or password"}`. The message is **the same** in all three cases. Different messages would let anyone find out which emails have accounts.
3. If `is_blocked` is true, return `403 {"error":"Account blocked"}`. This check comes **after** the password check, so only someone who knows the password learns the account is blocked.
4. Sign the JWT, set the cookie, and return `200` with the public user.

| Request | Success | Failures |
|---|---|---|
| `POST /api/auth/login` `{"email","password"}` | `200` public user + `Set-Cookie` | `400` validation · `401` wrong email or password · `403` blocked |

**Output / done looks like:**

```bash
curl -i -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"tanvir@eventtickets.test","password":"wrong-pass1"}'
# HTTP/1.1 401 Unauthorized
# {"error":"Invalid email or password"}
```

### T01.02.04 — Auth tests

**Goal:** `tests/auth.test.js` covers register and login.

**Depends on:** T01.02.03.

**The story:** CI must catch it if a later change breaks login.

**Technical depth:** Before each test, the test file empties the `users` table in CI's throwaway database. The tests:

| Test name | Pass condition |
|---|---|
| `register creates user and sets cookie` | 201, body has no `password_hash` or `passwordHash`, `Set-Cookie` contains `token=` and `HttpOnly` |
| `register stores lowercased email` | Register with `Tanvir@EventTickets.test`; the row's email is `tanvir@eventtickets.test` |
| `register rejects duplicate email` | Second register with the same email returns 409 |
| `register rejects ADMIN role` | 400, `details` names `role` |
| `register rejects weak password` | `password: "abcdefgh"` (no digit) returns 400 |
| `login works with correct password` | 200 and a cookie |
| `login gives same error for unknown email and wrong password` | Both return 401 with exactly `{"error":"Invalid email or password"}` |
| `login refuses blocked user` | Set `is_blocked = true` through Prisma; correct password returns 403 `Account blocked` |

**Output / done looks like:** `npm test` shows `tests/auth.test.js (8 tests)` passing, next to the E00 health tests.

### Acceptance criteria — F01.02

| AC ID | What must be true | How we prove it |
|---|---|---|
| AC01.02.01 | A person can register and log in with email and password (R2.1, email part). | Tests `register creates user and sets cookie` and `login works with correct password` pass in `server-ci`. The CI run link and the two `curl` outputs are saved to `evidence/E01/AC01.02.01/run-01/`. |
| AC01.02.02 | Passwords are stored only as bcrypt hashes and never returned by the API. | `SELECT email, left(password_hash, 7) FROM users;` shows `$2a$10$` or `$2b$10$` for each password account, and the register test checks the body. Output saved to `evidence/E01/AC01.02.02/run-01/`. |
| AC01.02.03 | Bad input is rejected on the server with 400 and field details, even when the client form is bypassed (R2.1; groundwork for R3.4). | Tests `register rejects ADMIN role` and `register rejects weak password` pass. A `curl` with an empty body is saved to `evidence/E01/AC01.02.03/run-01/`. |
| AC01.02.04 | Unknown email and wrong password give exactly the same 401 answer. | Test `login gives same error for unknown email and wrong password` passes. |

**Self-test:** Register yourself twice with the same email, once in capitals. The second attempt must return 409.

---

## 10. F01.03 — JWT cookie, `verifyToken` and `verifyRole`

**Sprint:** S1

**The story:** Login now sets a cookie, but no route checks it yet. After this feature, `GET /api/auth/me` tells the client who is logged in. Every private route can be guarded with `verifyToken`, and role-only routes with `verifyRole`. We also prove, on the live site, that the cookie survives the trip through Vercel's rewrite.

**User story:** "As the site owner, I want every private API to check who is calling and what role they have, so that a logged-in attendee cannot use organizer or admin APIs."

**Feature goal:** The JWT is signed and stored as described in ADR-E01-1, and `verifyToken` and `verifyRole` stop unknown, blocked and wrong-role callers (R2.2, R2.3).

**Done looks like:** The `/api/auth/me` commands in T01.03.02 give the shown output. The role test in T01.03.03 passes. The live check in T01.03.04 passes.

### T01.03.01 — Sign the JWT and set the cookie

**Goal:** One helper signs a JWT for a user and sets it as the `token` cookie. A second helper clears it.

**Depends on:** T01.01.01. Pulled forward before T01.02.02 (see section 7).

**The story:** Register, login and Google login (F01.04) must all end in exactly the same cookie. One helper guarantees that.

**Technical depth:** The token, using the `jsonwebtoken` package:

| Part | Value |
|---|---|
| Algorithm | HS256 |
| Payload | `{ "sub": "<user id>", "role": "ATTENDEE" }` plus `iat` (issued at) and `exp` (expires), added by the library |
| Secret | `JWT_SECRET` from `env.js`: at least 32 random characters. `env.js` refuses to start if it is missing or shorter. Generate one with `openssl rand -base64 48`. |
| Lifetime | 7 days (`expiresIn: "7d"`) |

Example payload, decoded:

```json
{ "sub": "6f1c2a9e-…", "role": "ATTENDEE", "iat": 1797000000, "exp": 1797604800 }
```

`exp − iat = 604800` seconds = 7 days. The payload holds no email, name or other private data, because anyone holding the token can decode it.

The cookie:

| Option | Value | Why |
|---|---|---|
| Name | `token` | Read by `verifyToken` and by the Next.js middleware (T01.05.03) |
| `httpOnly` | `true` | Page scripts cannot read it (ADR-E01-1) |
| `secure` | `true` when `NODE_ENV=production` | HTTPS only on the live site. `localhost` uses plain HTTP, so it is off there. |
| `sameSite` | `lax` | Not sent on requests started by other sites, except top-level link clicks |
| `path` | `/` | Sent for every path, so both `/api/*` and page requests carry it |
| `maxAge` | 7 days | The same as the token's lifetime |
| `domain` | not set | The cookie then belongs to whichever host the browser talked to. Through the rewrite, that is the client's domain. |

`POST /api/auth/logout` clears the cookie with the same name, path and flags, and returns `204`. It needs no `verifyToken`: logging out an already-logged-out browser is harmless.

**Environment variables added in E01** (server `.env.example` and Render):

| Variable | Required | Example (fake) | Used by |
|---|---|---|---|
| `JWT_SECRET` | yes | `change-me-to-48-random-base64-characters…` | T01.03.01 |
| `GOOGLE_CLIENT_ID` | yes | `1234-abc.apps.googleusercontent.com` | T01.04.02 |
| `CLIENT_URL` | yes from E01 | `https://event-tickets.vercel.app` | Links back to the client in later epics (E04 Stripe return URLs) |

**Output / done looks like:** Starting the server with `JWT_SECRET=short` prints `JWT_SECRET must be at least 32 characters` and exits with code 1.

### T01.03.02 — `verifyToken`, `GET /api/auth/me` and logout

**Goal:** `verifyToken` lets a request through only with a valid cookie for an existing, unblocked user, and puts that user on `req.user`.

**Depends on:** T01.03.01, T01.02.03.

**The story:** Tanvir reloads the page. The client asks the server "who am I?", and the server must answer from the cookie alone.

**Technical depth:** The cookie is read with the `cookie-parser` middleware. `verifyToken` steps:

1. No `token` cookie → `401 {"error":"Not logged in"}`.
2. `jwt.verify` fails (bad signature, expired, malformed) → `401 {"error":"Session expired, please log in again"}`. A token signed with a different secret fails here, so nobody can forge one without `JWT_SECRET`.
3. Load the user by `sub` from the database (ADR-E01-2). Not found (deleted user) → 401, same message as step 2.
4. `is_blocked` → `403 {"error":"Account blocked"}`.
5. Set `req.user = { id, role, email, name }` with values **from the database row**, not from the token, then call `next()`.

`GET /api/auth/me` is `verifyToken` plus a handler that returns the public user. `POST /api/auth/logout` is described in T01.03.01.

| Request | Success | Failures |
|---|---|---|
| `GET /api/auth/me` | `200` public user | `401` no or bad token · `403` blocked |
| `POST /api/auth/logout` | `204`, cookie cleared | — |

Tests added to `tests/auth.test.js`: `me returns user with cookie`, `me returns 401 without cookie`, `me returns 401 with token signed by another secret`, `me returns 403 when user is blocked after login`.

**Output / done looks like:**

```bash
curl -i -c jar.txt -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"tanvir@eventtickets.test","password":"Tanvir123"}'
curl -i -b jar.txt http://localhost:5000/api/auth/me
# HTTP/1.1 200 OK
# {"id":"…","name":"Tanvir","email":"tanvir@eventtickets.test","role":"ATTENDEE","photoUrl":null}
curl -i http://localhost:5000/api/auth/me
# HTTP/1.1 401 Unauthorized
# {"error":"Not logged in"}
```

### T01.03.03 — `verifyRole` and its short forms

**Goal:** `verifyRole(...roles)` lets a request through only if `req.user.role` is in the list. `verifyAdmin`, `verifyOrganizer` and `verifyAttendee` are ready-made versions.

**Depends on:** T01.03.02.

**The story:** In E02, admin routes must refuse Tanvir even though his token is valid. In E03, only organizers may create events. The checks are built and tested now, so later epics just attach them.

**Technical depth:** `verifyRole` always runs **after** `verifyToken`, which is what fills `req.user`. If the role is not allowed, it returns `403 {"error":"Forbidden"}`. It is 403, not 401, because the server knows who the caller is (R2.3). Route order example for later epics:

```
GET /api/admin/users      verifyToken → verifyAdmin → handler          (E02)
POST /api/events          verifyToken → verifyOrganizer → validate → handler   (E03)
```

There are no real role-only routes yet. So the test file builds a small Express router **inside the test only**, with `GET /admin-only` guarded by `verifyToken, verifyAdmin`. That router never ships in `src/`. The tests:

| Test name | Pass condition |
|---|---|
| `verifyAdmin blocks attendee with valid token` | Tanvir's cookie → 403 `{"error":"Forbidden"}` |
| `verifyAdmin blocks organizer` | Nusrat's cookie → 403 |
| `verifyAdmin allows admin` | A user whose role was set to `ADMIN` through Prisma → 200 |
| `verifyAdmin without cookie is 401, not 403` | No cookie → 401 |
| `role change applies on next request` | Change Tanvir to `ADMIN` in the database, reuse his old cookie → 200 (proves ADR-E01-2) |

**Output / done looks like:** `npm test` lists the five tests above as passing.

### T01.03.04 — Live check: the cookie passes through the rewrite

**Goal:** On the live site, login sets `token` on the Vercel domain, and reloading a private page keeps the user logged in.

**Depends on:** T01.03.02, T01.05.05, and both apps deployed with the E01 PRs merged.

**The story:** ADR-E00-5 and ADR-E01-1 both depend on one fact we have not seen yet: that Vercel passes the server's `Set-Cookie` header through an external rewrite unchanged. This is the most likely place for the live site to behave differently from localhost (R5.2).

**Technical depth:** Steps on the live client:

1. Open DevTools → Application → Cookies. No `token` yet.
2. Log in as Tanvir.
3. Check that `token` appears under the **Vercel** domain with HttpOnly ✓, Secure ✓, SameSite `Lax`.
4. Open `/dashboard` and press reload. The page shows "Hello, Tanvir (ATTENDEE)" and does not flash the login page.
5. Log out. `token` is gone, and `/dashboard` now redirects to `/login?redirect=%2Fdashboard`.

If step 3 fails (no cookie, or a cookie on the Render domain), switch to the fallback in ADR-E01-1, a Route Handler proxy, and repeat. Record which one was used in the ADR.

**Output / done looks like:** Screenshots of steps 3, 4 and 5.

### Acceptance criteria — F01.03

| AC ID | What must be true | How we prove it |
|---|---|---|
| AC01.03.01 | The server issues a JWT on login (HS256, 7 days, `sub` and `role` only), stored in an httpOnly cookie (R2.2). | Decode the token from a test response (e.g. paste it into a local JWT decoder, never a website). Payload saved to `evidence/E01/AC01.03.01/run-01/`. Test `register creates user and sets cookie` checks `HttpOnly`. |
| AC01.03.02 | `verifyToken` rejects missing, forged and expired-signature tokens with 401, and blocked users with 403 (R2.2). | Tests `me returns 401 without cookie`, `me returns 401 with token signed by another secret` and `me returns 403 when user is blocked after login` pass in `server-ci`; CI link saved to `evidence/E01/AC01.03.02/run-01/`. |
| AC01.03.03 | A valid token of the wrong role gets 403 from role middleware (R2.3). | Tests `verifyAdmin blocks attendee with valid token` and `verifyAdmin blocks organizer` pass; CI link saved to `evidence/E01/AC01.03.03/run-01/`. |
| AC01.03.04 | On the live site, the cookie is set on the client's domain and a reload of `/dashboard` stays logged in (R2.4, live part). | Screenshots from T01.03.04 saved to `evidence/E01/AC01.03.04/run-01/` with the date and both deployed commit IDs. |
| AC01.03.05 | `JWT_SECRET` exists only in environment variables, and the server refuses to start without a strong one (R2.5). | `git grep -n "JWT_SECRET"` in the server repo shows only `env.js`, `.env.example` (fake value) and the CI workflow (test value). Output and the T01.03.01 start-up output saved to `evidence/E01/AC01.03.05/run-01/`. |

**Self-test:** Log in, copy the `token` value from DevTools, change one character in its last part, paste it back and reload. You must be logged out (401 from `/api/auth/me`).

---

## 11. F01.04 — Google login

**Sprint:** S1

**The story:** Rima does not want another password. After this feature, she clicks "Sign in with Google" on the login page and picks her Google account. She lands on the site logged in, with the same `token` cookie that a password login gives. If her email already had a password account, the two are joined into one.

**User story:** "As a visitor, I want to sign in with my Google account, so that I do not need to create and remember a new password."

**Feature goal:** `POST /api/auth/google` turns a Google ID token into our own JWT cookie (R2.1, Google part, ADR-E01-3).

**Done looks like:** On the live site, Google sign-in works for a new account and for an account that already has a password.

### T01.04.01 — Google Cloud OAuth client

**Goal:** A Google Cloud "OAuth client ID" of type Web application exists, and its client ID is set in both apps.

**Depends on:** E00 (the live Vercel domain is known).

**The story:** Google gives ID tokens only to apps registered in its console, and only on the web addresses listed there.

**Technical depth:** In Google Cloud Console → APIs & Services → Credentials, create an OAuth client ID (Web application). You also need a consent screen with the app name and support email. Set **Authorized JavaScript origins** to `http://localhost:3000` and `https://<client-host>`. No redirect URI is needed, because the button returns the token to the page directly.

The client ID is **not** a secret: it appears in the page. It goes in two places: `GOOGLE_CLIENT_ID` on the server (to check `aud`) and `NEXT_PUBLIC_GOOGLE_CLIENT_ID` on the client (to show the button). The `NEXT_PUBLIC_` prefix tells Next.js to include the value in browser code. No client secret is needed for this flow. Whether the consent screen must be published, or can stay in "Testing" mode with listed test users, for reviewers to sign in is **to be verified**.

**Output / done looks like:** Screenshot of the credentials page showing both origins, saved to `evidence/E01/AC01.04.02/run-01/`.

### T01.04.02 — `POST /api/auth/google`

**Goal:** The server checks a Google ID token and logs the person in.

**Depends on:** T01.04.01, T01.03.01.

**The story:** The browser sends us the token Google gave it. We must not trust it just because it arrived. We check that Google signed it and that it was made for our app.

**Technical depth:** The Google check is wrapped in `src/services/google.service.js`, one function that takes the token and returns `{ googleId, email, emailVerified, name, picture }`. Tests replace this module with a fake (section 5). Inside, it uses `google-auth-library`'s `verifyIdToken` with `audience: GOOGLE_CLIENT_ID`. That checks Google's signature against Google's public keys, the expiry, the issuer and the `aud`.

The handler steps:

1. Body `{ "credential": "<ID token>" }` validated by Zod (non-empty string).
2. Check the token. If the check fails → `401 {"error":"Google sign-in failed"}`.
3. If `emailVerified` is false → `401`, same message (ADR-E01-6 needs a confirmed email).
4. Find a user by `google_id`. If none, find one by lowercased email and **link** it: save `google_id`, and `photo_url` if empty. If still none, create a user with role `ATTENDEE`, `password_hash = null`, and the Google name and picture. A Google user who wants to organize events is given the role by the admin (E02).
5. If the user is blocked → `403 {"error":"Account blocked"}`.
6. Sign the JWT, set the cookie, and return `200` with the public user.

| Request | Success | Failures |
|---|---|---|
| `POST /api/auth/google` `{"credential"}` | `200` public user + `Set-Cookie` | `400` missing credential · `401` bad token or unverified email · `403` blocked |

Tests with the fake service: `google creates new attendee`, `google links existing email account`, `google rejects unverified email`, `google rejects bad token`, `google refuses blocked user`.

**Output / done looks like:** The five tests pass. Locally, `curl -X POST …/api/auth/google -d '{"credential":"abc"}'` returns `401 {"error":"Google sign-in failed"}`.

### T01.04.03 — Google sign-in button on the client

**Goal:** The login and register pages show a "Sign in with Google" button that completes login.

**Depends on:** T01.04.02, T01.05.02.

**The story:** Rima is on `/login?redirect=%2Fdashboard`. She clicks the Google button and should end up on `/dashboard`, the same as a password login.

**Technical depth:** `GoogleOAuthProvider` from `@react-oauth/google` wraps the app with `NEXT_PUBLIC_GOOGLE_CLIENT_ID`. The `GoogleLogin` component's success callback receives `credential` (the ID token). It calls the AuthContext's `loginWithGoogle(credential)`, which posts to `/api/auth/google` and then follows the same redirect rule as password login (T01.05.04). On error, the page shows "Google sign-in failed. Try again or use your email." The button only works on the origins listed in T01.04.01. A Vercel preview URL is not listed, so Google sign-in is not tested on previews.

**Output / done looks like:** On localhost, clicking the button with a real Google account ends on `/dashboard`, and DevTools shows the `token` cookie.

### Acceptance criteria — F01.04

| AC ID | What must be true | How we prove it |
|---|---|---|
| AC01.04.01 | The server accepts only verified Google tokens made for our client ID, and creates, links or refuses accounts as described (R2.1, Google part). | The five tests in T01.04.02 pass in `server-ci`; CI link saved to `evidence/E01/AC01.04.01/run-01/`. |
| AC01.04.02 | Google sign-in works on the live site and ends with our own `token` cookie, not a Google session (R2.1, R2.2). | Screen recording or screenshots of a live Google sign-in plus the DevTools cookie, saved to `evidence/E01/AC01.04.02/run-01/` with the date. |

**Self-test:** Register with email and password using your own Gmail address, log out, then use "Sign in with Google" with the same address. `SELECT count(*) FROM users WHERE email = '<your gmail>';` must return `1`.

---

## 12. F01.05 — Client auth and private routes

**Sprint:** S1

**The story:** The server can log people in, but the website has no login page. After this feature, the client has `/login` and `/register` pages that check input before sending it. Every component knows who is logged in. Opening a private page while logged out goes to login and then back to the same page.

**User story:** "As a visitor who opened a private link, I want to be sent to login and then straight back to that link, so that I do not have to find the page again."

**Feature goal:** Login and register pages with client validation, a shared auth state, and private routes with a safe redirect back (R2.4).

**Done looks like:** Item 6 in section 3 works on localhost and on the live site.

### T01.05.01 — `AuthContext`

**Goal:** `src/context/AuthContext.js` gives every component the current user and the auth actions.

**Depends on:** T01.03.02.

**The story:** The navbar needs Tanvir's name, and the login page needs a `login` function. Both read them from one place.

**Technical depth:** The context provides:

| Value | Meaning |
|---|---|
| `user` | The public user, or `null` |
| `loading` | `true` until the first `/api/auth/me` answer arrives, so pages can show "Loading…" instead of wrongly showing "logged out" |
| `login(email, password)` | Posts to `/api/auth/login`, sets `user` on success, returns server errors to the form |
| `register(data)` | Posts to `/api/auth/register` |
| `loginWithGoogle(credential)` | Posts to `/api/auth/google` (T01.04.03) |
| `logout()` | Posts to `/api/auth/logout`, sets `user` to `null`, goes to `/` |
| `refresh()` | Calls `/api/auth/me` again (used by E02 after a role change) |

On first load it calls `GET /api/auth/me` once. A 401 there is normal ("not logged in") and is not shown as an error. All requests are same-origin `/api/*` calls (ADR-E00-5), so the browser sends the cookie automatically, and no token ever touches JavaScript.

**Output / done looks like:** With a `token` cookie present, a test component that prints `user.name` shows `Tanvir` after reload.

### T01.05.02 — Login and register pages with client validation

**Goal:** `/login` and `/register` pages that check input in the browser and also show the server's errors.

**Depends on:** T01.05.01.

**The story:** Tanvir types `tanvir@` and a 5-letter password. He should see both problems before anything is sent.

**Technical depth:** The client has its own copy of the schemas in `src/lib/validation/auth.js`, with the same rules as the server's `auth.schema.js` (ADR-E01-7). The form runs them on submit and shows each message under its field. If the server still answers 400, its `details` are mapped onto the same fields. Server errors such as 401 and 409 are shown above the form.

`/register` has a role choice with two options, "I want to buy tickets" (`ATTENDEE`) and "I want to organize events" (`ORGANIZER`). Both pages disable the submit button while waiting, so a double click cannot send two requests. Both pages keep the `redirect` query value when linking to each other ("No account? Register").

Client validation only makes the form friendlier. The server check (T01.02.01) is the one that protects the data, because anyone can skip the form and call the API with `curl`.

**Output / done looks like:** Submitting `/register` with an empty form shows four field messages and sends no network request (DevTools Network tab stays empty).

### T01.05.03 — Next.js middleware for private routes

**Goal:** A logged-out visitor opening a private path is redirected to login before the page renders.

**Depends on:** T01.05.02.

**The story:** Tanvir's friend opens `https://<client-host>/dashboard` from a shared link. They are not logged in, and they should see login, not a broken dashboard.

**Technical depth:** `src/middleware.js` runs on Vercel before matching pages render. In newer Next.js versions this file was renamed `proxy.js`; which name the installed version uses is **to be verified**. Its matcher covers:

```
/dashboard/:path*
/bookings/:path*
/checkout/:path*
```

If the request has no `token` cookie, it redirects to `/login?redirect=<path and query, URL-encoded>`. For example, `/dashboard?tab=bookings` becomes `/login?redirect=%2Fdashboard%3Ftab%3Dbookings`.

The middleware only checks that the cookie **exists**. It does not verify the signature, because `JWT_SECRET` lives only on the server, and copying it to Vercel would put the secret in two places. A forged or expired cookie gets past the middleware, but then `/api/auth/me` and every private API return 401, and the page sends the user to login. The server stays the real check (R2.2).

This is also why private pages survive a reload on the live site (R5.2). The middleware runs on Vercel for every request, including a hard reload, and it can see the cookie, because the cookie belongs to the Vercel domain (ADR-E01-1).

**Output / done looks like:**

```bash
curl -i https://<client-host>/dashboard
# HTTP/2 307
# location: /login?redirect=%2Fdashboard
```

### T01.05.04 — Redirect back after login, safely

**Goal:** After any login (password or Google), the browser goes to the `redirect` value if it is a safe internal path, otherwise to `/dashboard`.

**Depends on:** T01.05.03.

**The story:** The friend from T01.05.03 logs in and expects to land on `/dashboard?tab=bookings`, not the home page.

**Technical depth:** The rule: use `redirect` only if it starts with `/` **and** does not start with `//`. `//evil.example` is a valid URL that browsers read as "another website". Anything else (missing, `https://…`, `//…`, `javascript:…`) falls back to `/dashboard`.

| `redirect` value | Goes to |
|---|---|
| `/dashboard?tab=bookings` | `/dashboard?tab=bookings` |
| `https://evil.example` | `/dashboard` |
| `//evil.example` | `/dashboard` |
| missing | `/dashboard` |

The rule is one small pure function in `src/lib/safeRedirect.js`, so it is easy to read and test. A logged-in user who opens `/login` is sent straight to the same target.

Reading the query string on the login page uses `useSearchParams`. Whether the installed Next.js version needs that component wrapped in `Suspense` for `next build` to pass is **to be verified** in CI.

**Output / done looks like:** Opening `/login?redirect=//evil.example` and logging in ends on `/dashboard`.

### T01.05.05 — Placeholder `/dashboard` and logout

**Goal:** `/dashboard` shows the logged-in user's name and role, and has a Logout button. The navbar shows Login and Register, or the user's name and Logout.

**Depends on:** T01.05.04.

**The story:** The redirect needs somewhere to land. E02 replaces this page with a separate dashboard for each role.

**Technical depth:** The page reads `user` from AuthContext. While `loading` is true it shows "Loading…". If `/api/auth/me` returned 401 (for example, an expired token got past the middleware), it sends the user to `/login?redirect=%2Fdashboard`. Otherwise it shows `Hello, Tanvir (ATTENDEE)`. Logout calls `logout()` from the context.

**Output / done looks like:** Logged in as Nusrat, `/dashboard` shows `Hello, Nusrat (ORGANIZER)`. After Logout, the navbar shows Login and Register again.

### Acceptance criteria — F01.05

| AC ID | What must be true | How we prove it |
|---|---|---|
| AC01.05.01 | Opening a private route while logged out redirects to `/login` with the path in `redirect`, and after login the browser returns to it (R2.4). | Screen recording or screenshots on the live site: open `/dashboard?tab=bookings` logged out → login page with the encoded `redirect` → log in → back on `/dashboard?tab=bookings`. Saved to `evidence/E01/AC01.05.01/run-01/`. |
| AC01.05.02 | `redirect` values that leave the site are ignored. | Manual run of the four rows in the T01.05.04 table on localhost; results saved to `evidence/E01/AC01.05.02/run-01/`. |
| AC01.05.03 | Register and login forms validate input in the browser before sending (R2.1; groundwork for R3.4). | Screenshot of the empty-form errors with the empty Network tab, saved to `evidence/E01/AC01.05.03/run-01/`. |
| AC01.05.04 | Client secrets and settings come from environment variables, and none is committed (R2.5). | `git grep -n "apps.googleusercontent.com"` in the client repo finds only `.env.example`; output saved to `evidence/E01/AC01.05.04/run-01/`. The ADR-E01-1 file exists in `docs/adr/` with the token-storage reasoning the README will use in E06. |
| AC01.05.05 | `client-ci` (lint and build) is green with the new pages. | CI link saved to `evidence/E01/AC01.05.05/run-01/`. |

**Self-test:** Open a private window, go to `/dashboard`, log in, then press the browser's Back button. You should not land on the login form again while logged in. If you do, the login page is sending logged-in users onward as T01.05.04 says.

---

## 13. Epic exit checklist

- [ ] All ACs from AC01.01.01 to AC01.05.05 pass, with evidence saved
- [ ] ADR-E01-1 to ADR-E01-7 written in `docs/adr/`. ADR-E01-1 records whether the rewrite or the Route Handler fallback carries the cookie.
- [ ] `server-ci` and `client-ci` green on `main`
- [ ] `.env.example` in both repos lists every new variable with a fake value
- [ ] Render and Vercel have the new variables: `JWT_SECRET`, `GOOGLE_CLIENT_ID`, `CLIENT_URL`, `NEXT_PUBLIC_GOOGLE_CLIENT_ID`
- [ ] Placeholders in section 5 are still accurate
- [ ] Demo works on the live site: register Nusrat, log in as Tanvir, sign in with Google, reload `/dashboard`, log out
- [ ] `epic/E01-auth` deleted in both repos, after its last PR merges

---

## 14. What the next epic picks up

After E01, the site knows who everyone is, but everyone sees the same thing. Nusrat (organizer) and Tanvir (attendee) both land on one placeholder `/dashboard` with the same empty page. No admin account exists, so nobody can see all users, change a role or block someone. A Google user who wants to organize events has no way to become an organizer. `verifyAdmin` works, but no real route uses it yet.

**E02 — [E02-roles-and-admin.md](E02-roles-and-admin.md)** fixes this. It adds:

- `/dashboard` redirecting by role to `/dashboard/attendee`, `/dashboard/organizer` or `/dashboard/admin`, each with its own menu;
- a client role guard, so a user who types another role's dashboard path is sent to their own;
- the admin API, `GET /api/admin/users`, `PATCH /api/admin/users/:id/role` and `PATCH /api/admin/users/:id/block`, guarded by `verifyToken` and `verifyAdmin`;
- the admin Users page;
- `npm run seed`, which creates the admin from `ADMIN_EMAIL` and `ADMIN_PASSWORD`.

What E02 reuses from E01:

- the `users` table, with `role` and `is_blocked` already in place;
- `verifyToken`, which reads the role and blocked flag from the database on every request (ADR-E01-2), so admin changes apply on the next request with no extra work;
- `verifyAdmin` and the other role checks;
- the `validate` middleware and Zod;
- the public-user helper;
- `AuthContext` and its `refresh()`;
- the Next.js middleware that already protects `/dashboard/*`.
