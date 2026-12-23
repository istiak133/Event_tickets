# Event Tickets — Epic Index

This folder holds the plan for the Event Tickets project. There is one Markdown file per epic. Read this index first. It lists every epic, the order they come in, the running example used in every file, and the rules for branches and pull requests.

The source documents are:

- `_Web Instructor Trainee.pdf` (the hiring brief; it is our backlog)
- `epic-writing-rules.md` (how these files are written)

---

## 1. The project in one paragraph

Event Tickets is a web app where **organizers** publish events with a fixed number of seats, **attendees** buy tickets and pay online, and an **admin** manages users and watches all payments. When an attendee buys tickets, the number of available seats goes down, and it can never go below zero, even when many people buy at the same time.

Roles: Attendee, Organizer, Admin.

---

## 2. Decisions already made

| Decision | Choice | Decided by |
|---|---|---|
| Repositories | Two public repos: `istiak133/Event_tickets` (Next.js client + these docs) and `istiak133/Event_tickets-server` (Express API) | User, 2026-12-23 |
| Database | PostgreSQL, accessed through the Prisma ORM | User, 2026-12-23 |
| Payment gateway | Stripe in test (sandbox) mode | User, 2026-12-23 |

Other choices (language, hosting, token storage and so on) are **proposed** inside each epic and decided in an ADR there.

---

## 3. The epic list

Each epic depends only on epics above it. The "Brief items" column lists the requirement IDs from section 5 that the epic delivers.

| ID | File | Title | One-line goal | Depends on | Brief items |
|---|---|---|---|---|---|
| E00 | [E00-foundation-and-ci.md](E00-foundation-and-ci.md) | Foundation and CI | Both repos exist, a hello-world client and server are live, and no code reaches `main` without a green CI run. | — | R2.5 (env part), R5.2 (skeleton), R5.3 |
| E01 | [E01-auth-and-jwt.md](E01-auth-and-jwt.md) | Authentication and JWT | A person can register, log in with email or Google, receive a server-issued JWT, and reach private pages and APIs only when logged in. | E00 | R2.1, R2.2, R2.3, R2.4, R2.5 |
| E02 | [E02-roles-and-admin.md](E02-roles-and-admin.md) | Roles and admin control | Each role lands on its own dashboard with its own menu, and the admin can list users, change a role and block a user. | E01 | R1.1, R1.2, R1.4 |
| E03 | [E03-events-crud-and-listing.md](E03-events-crud-and-listing.md) | Events CRUD and listing | Organizers create, edit and delete their own events, and anyone can search, filter, sort and page through events on the server. | E02 | R3.1 (events), R3.2, R3.3, R3.4 |
| E04 | [E04-booking-and-payment.md](E04-booking-and-payment.md) | Booking and Stripe payment | An attendee opens an event, books tickets, pays with Stripe, and the server verifies the payment before confirming. Seats never go below zero. | E03 | R3.1 (bookings), R4.1, R4.2, R4.3 |
| E05 | [E05-dashboards-and-history.md](E05-dashboards-and-history.md) | Dashboards, stats and history | Every dashboard shows real numbers, attendees see their booking history with payment status, and the admin sees every payment. | E04 | R1.3, R4.4 |
| E06 | [E06-polish-and-submission.md](E06-polish-and-submission.md) | Polish, deployment and submission | The app works on mobile, tablet and desktop with loading, empty and error states, reloads cleanly on the live site, and the README covers every required item. | E05 | R5.1, R5.2, R5.4 |

Optional bonus work (PDF ticket download, email on payment) is not in any epic. It is done only if E06 finishes with time left.

The two teaching videos (Hiring Task 2) are not software, so they are not epics. They are recorded after E04 at the earliest, because they must use our own finished code.

---

## 4. Schedule

The deadline is **24 December 2026, 11:59 PM**. The sprints below are continuous and leave the evening of 24 December for the videos and the submission form.

| Sprint | Time | Epics |
|---|---|---|
| S1 | 23 Dec, afternoon to night | E00, E01, E02 |
| S2 | 24 Dec, morning | E03, E04 |
| S3 | 24 Dec, early afternoon | E05, E06 |
| S4 | 24 Dec, late afternoon to 11:59 PM | Videos and submission (not an epic) |

This is very tight. If a sprint slips, the bonus work goes first, then visual polish. The mandatory items are never dropped.

---

## 5. Requirement IDs from the brief

The brief has no IDs, so we give every mandatory bullet one. Each ID must appear in exactly one epic's acceptance criteria (two epics for R3.1 and R5.2, as shown above). Section 7 of the writing rules says to check this with a script, not by eye:

```bash
for id in R1.1 R1.2 R1.3 R1.4 R2.1 R2.2 R2.3 R2.4 R2.5 R3.1 R3.2 R3.3 R3.4 \
          R4.1 R4.2 R4.3 R4.4 R5.1 R5.2 R5.3 R5.4; do
  grep -lq "$id" docs/epics/E0*.md && echo "ok      $id" || echo "MISSING $id"
done
```

| ID | Requirement (from the brief) |
|---|---|
| R1.1 | 2 to 3 roles, each with different permissions. |
| R1.2 | After login, each role lands on its own dashboard with its own menu and data. |
| R1.3 | Dashboards show real data from the database, including at least one stats overview (counts, totals or a chart). |
| R1.4 | The admin can view all users, change a user's role and block a user. |
| R2.1 | Email and password registration and login, plus Google login. |
| R2.2 | The server issues a JWT on login, and middleware verifies it on every private API. |
| R2.3 | Role-checking middleware (for example `verifyAdmin`) blocks users from calling APIs outside their role, even with a valid token. |
| R2.4 | Private routes on the frontend, with a redirect back to the intended page after login. |
| R2.5 | Secrets live in environment variables. The README explains where the token is stored and why. |
| R3.1 | Full create, read, update and delete on at least two tables (here: `events` and `bookings`). |
| R3.2 | Users can edit or delete only their own data, and the server checks ownership. |
| R3.3 | The main listing page supports server-side search, filter, sort and pagination. |
| R3.4 | Input is validated on both the client and the server. |
| R4.1 | A complete flow: browse, open a details page, book, pay online, and save to the database. |
| R4.2 | Payment through Stripe in sandbox mode, verified on the server before the booking is confirmed. |
| R4.3 | A status flow handled by the right role, with at least one business rule enforced on the server (here: no overselling seats). |
| R4.4 | Users see their booking history with payment status, and the admin sees all payments in the dashboard. |
| R5.1 | Responsive on mobile, tablet and desktop, with loading, empty and error states. |
| R5.2 | Client and server both live. Reloading a private route on the live site does not break the page. |
| R5.3 | Public GitHub repos for client and server, with a meaningful commit history, not one giant commit. |
| R5.4 | A README covering the problem, roles, features, tech stack, live links, admin login, and one design decision and why. |

---

## 6. The running example

Every epic file uses the same people, event and numbers. Do not change them in one file without changing them everywhere.

| Thing | Value |
|---|---|
| Admin | `admin@eventtickets.test` |
| Organizer | Nusrat, `nusrat@eventtickets.test` |
| Attendee 1 | Tanvir, `tanvir@eventtickets.test` |
| Attendee 2 | Rima, `rima@eventtickets.test` |
| Event | "Dhaka Tech Fest 2026", category `Tech`, held on 15 January 2027 in Dhaka |
| Seats | 100 in total |
| Ticket price | 500 BDT per ticket |
| Tanvir's booking | 2 tickets, total 1,000 BDT; available seats go from 100 to 98 |
| Rush case | When only 3 seats are left, Tanvir and Rima each try to book 2 at the same moment. Exactly one succeeds, and 1 seat is left. |

Whether Stripe test mode accepts the `bdt` currency is **to be verified** before E04. If it does not, the example switches to USD everywhere (5 USD per ticket).

---

## 7. Names used across all files

These names must be the same in every epic file and in the code.

| Kind | Names |
|---|---|
| Database tables | `users`, `events`, `bookings`, `payments` |
| Roles (enum `Role`) | `ATTENDEE`, `ORGANIZER`, `ADMIN` |
| Booking status (enum `BookingStatus`) | `PENDING`, `PAID`, `COMPLETED`, `CANCELLED` (final list decided in E04) |
| API prefix | Every server route starts with `/api` |
| Branches | `epic/E00-foundation`, `epic/E01-auth`, `epic/E02-roles-admin`, `epic/E03-events`, `epic/E04-booking-payment`, `epic/E05-dashboards`, `epic/E06-polish` |

---

## 8. How we work: branches, pull requests and CI

1. **One branch per epic.** It has the same name in both repos, for example `epic/E01-auth`. A repo that an epic does not touch gets no branch.
2. **Many pull requests per epic.** One PR usually holds one feature (for example F01.02). The PR title starts with the epic and feature ID: `E01 · F01.02 Email and password login`.
3. **Nobody pushes to `main`.** `main` is protected: changes arrive only through a PR, and the PR can merge only when CI is green. The protection applies to the repo owner too. The one exception is the very first commit that creates `main`; see E00.
4. **Merge with a merge commit, never squash or rebase.** The same epic branch is reused for the next PR. A squash merge would make the next PR show the already-merged commits again and cause conflicts. Merge commits also keep the "meaningful commit history" the brief asks for.
5. **After each merge, update the branch before working on:**

   ```bash
   git checkout epic/E01-auth
   git pull origin main
   ```

6. **Small commits with clear messages**, for example `feat(auth): hash passwords with bcrypt`. One idea per commit.
7. **The branch is deleted only when the epic is finished.** Automatic branch deletion on merge is turned off, because we reuse the branch.
