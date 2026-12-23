# E06 — Polish, deployment and submission

| Field | Value |
|---|---|
| Epic ID | E06 |
| Owner | Both repos: `istiak133/Event_tickets` (client) and `istiak133/Event_tickets-server` (server) |
| Depends on | E05 (and through it E00–E04) |
| Sprint | S3 (24 December 2026, early afternoon) |
| Features | F06.01 Responsive layout · F06.02 Loading, empty and error states · F06.03 Live production hardening · F06.04 Demo seed · F06.05 READMEs · F06.06 Final checks |
| Release gate | The submission form is filled only after every AC in this file passes on the **live** sites, not only locally. |
| Brief items | R5.1, R5.2, R5.4 (and the README part of R2.5) |
| Source documents | `_Web Instructor Trainee.pdf`, `epic-writing-rules.md`, [README.md](README.md) (the epic index), [E05-dashboards-and-history.md](E05-dashboards-and-history.md) |

---

## 1. The story so far

Every feature the brief asks for now exists. Nusrat can register as an organizer, log in, and publish "Dhaka Tech Fest 2026" with 100 seats at 500 BDT. Tanvir can find it with the search box, open its details page, book 2 tickets, and pay 1,000 BDT with Stripe's test card. The server verifies the payment, so his booking becomes `PAID` and the event shows 98 seats left. When Tanvir and Rima both try to book 2 of the last 3 seats at the same moment, exactly one of them succeeds. Nusrat's dashboard shows 2 tickets sold and 1,000 BDT revenue. The admin sees the payment, can change Rima's role, and can block a user.

What earlier epics built:

- **E00:** two repos, CI, protected `main`, and the client on Vercel, the server on Render and the database on Neon.
- **E01:** registration, login with email and with Google, the JWT in an httpOnly cookie, `verifyToken` and `verifyRole`, and private routes that redirect back after login.
- **E02:** one dashboard per role, admin user management, and the admin seed.
- **E03:** events CRUD, plus the public listing with server-side search, filter, sort and pagination.
- **E04:** bookings, the seat hold, Stripe Checkout, server-side verification, and the status flow.
- **E05:** stats, charts, attendee booking history, organizer check-in, and the admin payments and events pages.

What is still missing or weak:

- Most pages were built and checked on a laptop screen. Nobody has tested them at phone width (375 px) or tablet width (768 px).
- Some pages show nothing while data loads. A failed request shows a blank area instead of a message. An empty list shows an empty table instead of saying "no bookings yet".
- The live sites have only been checked one feature at a time. Nobody has reloaded every private route on the live client, and nobody has done one full purchase on production from start to end.
- A reviewer who opens the live site sees an empty database. The brief needs test logins for every role, and there are none to share yet.
- Both READMEs are still the one-line stubs from E00, plus the live links added in T00.05.04.

---

## 2. What this epic is about

### The problem

A reviewer will spend a few minutes with the project. They open the live client link on whatever device they have. They log in with the test accounts we give them, reload a dashboard page, and read the README. If the page breaks on a phone, a reload logs them out or shows a 404, the database is empty, or the README does not say where the token is stored, the working features underneath do not count for much. The brief lists all of these as mandatory (R5.1, R5.2, R5.4, R2.5).

### Why now

Polish and documentation are done last on purpose. Every page must exist before we can check it at three widths. Every feature must exist before the README can describe it. The live env vars can only be finalised once the last one (`STRIPE_WEBHOOK_SECRET`, from E04) exists. Doing this earlier would mean doing it twice. It is still an epic of its own, not "whatever time is left", because the brief marks these items as mandatory.

### What we will solve

1. Make every page usable at 375, 768 and 1280 pixels wide.
2. Give every data-loading area a loading state, an empty state and an error state.
3. Check every production setting (env vars, Google origins, Stripe webhook). Prove that reloading every private route on the live site works.
4. Fill the live database with demo users and events, so a reviewer has test logins for each role.
5. Write the full README in both repos, covering every R5.4 item and the token storage explanation from R2.5.
6. Run the final checks: the requirement-ID script, a full live purchase, and the submission form items.

### What we will NOT do

There is no later epic. Everything below is either outside the software or optional:

| Not in E06 | Where it goes |
|---|---|
| The two teaching videos (Hiring Task 2) | Sprint S4, after this epic (section 14) |
| Filling the submission form | Sprint S4, after the videos (section 14) |
| PDF ticket download, email on payment, TanStack Query | Optional bonus, only if S4 has time left (section 14) |
| Refunds for `PAID` bookings | Out of scope for the whole project (decided in E04) |
| New features of any kind | Out of scope. E06 only finishes and checks what exists. |

---

## 3. Epic goal and what "done" looks like

**Goal:** The live app works and looks right on a phone, a tablet and a desktop. Every private page survives a reload on the live site. A reviewer can log in as each role with the published demo accounts, and both READMEs answer every question the brief asks.

**Done looks like:**

1. In Chrome DevTools device mode at 375, 768 and 1280 px, every page in the table in T06.01.02 has no horizontal scroll bar and no cut-off text or buttons.
2. With the network throttled to "Slow 4G", every data area first shows a skeleton or spinner. With the server stopped, it shows an error message with a "Try again" button.
3. Logged in on the live client, pressing F5 on each private route in T06.03.02 shows the same page again. It never shows a 404 and never sends you to the login page.
4. On the live client, `tanvir@eventtickets.test` books 2 tickets for "Dhaka Tech Fest 2026", pays with card `4242 4242 4242 4242`, and sees the booking as `PAID` with "Paid" in his history. The admin's payments page shows the new payment.
5. Both READMEs on GitHub show every heading in the outline in T06.05.01 and T06.05.02.
6. The requirement-ID script from the [epic index](README.md), section 5, prints `ok` for all 21 IDs and no `MISSING` line.

---

## 4. Before you start, learn these

Each concept below only uses ideas from the rows above it.

| Concept | Plain meaning | Needed by |
|---|---|---|
| Viewport | The visible area of the browser window. Its width in CSS pixels decides which layout is shown. | T06.01.01 |
| Responsive design | One page whose layout changes with the viewport width: for example one column on a phone, two on a tablet, three on a desktop. | T06.01.01 |
| Breakpoint | The viewport width at which the layout changes. Tailwind's `md:` prefix means "from 768 px wide and up"; `lg:` means "from 1024 px". | T06.01.01 |
| Mobile-first | Write the phone layout as the default style, then add wider layouts with breakpoint prefixes. Tailwind works this way. | T06.01.02 |
| DevTools device mode | A Chrome tool (Ctrl/Cmd+Shift+M) that shows a page at a chosen viewport width without a real phone. | T06.01.02 |
| Loading state | What the user sees while data is on its way, for example a grey skeleton in the shape of the coming content. | T06.02.01 |
| Empty state | What the user sees when the request worked but there is nothing to show, for example "You have no bookings yet" with a link to browse events. | T06.02.02 |
| Error state | What the user sees when the request failed: a short message and a way to retry. It never shows a blank area or a stack trace. | T06.02.03 |
| `loading.js`, `error.js`, `not-found.js` | Special Next.js App Router files. `loading.js` is shown while a page's server part loads. `error.js` catches an error thrown while rendering and shows a fallback. `not-found.js` is shown for unknown URLs. | T06.02.01, T06.02.03 |
| Network throttling | A DevTools setting that slows the network on purpose (for example "Slow 4G"), so loading states become visible. | T06.02.01 |
| Hard reload of a private route | Pressing F5 on a page like `/dashboard/attendee`. The browser asks the server for that URL from scratch, so no in-memory app state is left to help. | T06.03.02 |
| Production environment | The live copies of the apps (Vercel, Render, Neon) with their own env vars. They are separate from the `.env` file on the laptop. | T06.03.01 |
| Authorized JavaScript origin | A web address listed in the Google Cloud console as allowed to show the Google login button for our client ID. An unlisted address gets an error from Google. | T06.03.01 |
| Webhook endpoint | The server URL that Stripe sends events to (here `POST /api/payments/webhook`). It is registered in the Stripe dashboard, and each endpoint has its own signing secret. | T06.03.01 |
| Seed script | A script that puts known starting data (users, events) into a database. Ours is `prisma/seed.js`, run with `npm run seed`. | T06.04.01 |
| Upsert | "Update if it exists, insert if it does not." With upserts, running the seed twice gives the same result instead of duplicates or an error. | T06.04.01 |
| README | The `README.md` file at the top of a repo. GitHub shows it on the repo's front page. | T06.05.01 |

---

## 5. What is real and what is a placeholder

This is the last epic, so every placeholder from earlier epics must be real by its end. The table lists the ones that end here, and what stays deliberately limited.

| Part | What it is in E06 | Status after E06 |
|---|---|---|
| README in each repo | Was a one-line stub plus live links (E00) | **Real:** the full README with every R5.4 item and the R2.5 token explanation |
| `prisma/seed.js` | Was admin-only (E02) | **Real:** admin, Nusrat, Tanvir, Rima and demo events, safe to run twice |
| Loading, empty and error states | Some pages had them from earlier epics (E00 home health line, E03 listing); others did not | **Real** on every data area (T06.02.04 lists them) |
| Live sites | Checked feature by feature | **Real:** fully checked end to end, including private-route reloads and one live purchase |
| Stripe | Test mode (sandbox) | Stays test mode on purpose; the brief asks for sandbox |
| Render free instance sleep | First request after idle is slow (E00, **to be verified**) | Stays. The README warns reviewers (T06.05.02). |
| Bonus features | Not built | Optional, section 14 |

---

## 6. Decisions to make (ADRs)

Every choice below is **proposed, decided in an ADR** during this epic.

| ADR ID | Decision | Proposed choice | Main alternative | Why |
|---|---|---|---|---|
| ADR-E06-1 | Which widths we test | 375 px (phone), 768 px (tablet), 1280 px (desktop) | Test every Tailwind breakpoint | These three are the common phone, tablet and laptop widths, and they fall on both sides of `md` (768) and `lg` (1024). Testing more widths costs time we do not have. |
| ADR-E06-2 | Shape of the loading state | Skeletons for lists, cards and tables; a small spinner inside buttons that are sending a request | A full-page spinner | A skeleton keeps the page layout still, so content does not jump when it arrives. A full-page spinner hides the parts of the page that are already there. |
| ADR-E06-3 | How demo users get their passwords | Seed reads `ADMIN_EMAIL`, `ADMIN_PASSWORD` (from E02) and one `SEED_DEMO_PASSWORD` for the demo organizer and attendees, from env vars | Hard-code passwords in `seed.js` | The repos are public. A password in code stays in Git history forever. The demo passwords are still published in the README, because the brief requires test logins, but they belong to demo-only accounts. |
| ADR-E06-4 | Where demo data lives | In the one production Neon database | A separate demo database | There is only one live site, and the reviewer uses it. A second database would need a second server. |
| ADR-E06-5 | README split | Each repo has its own full README. The client README is the main one (problem, roles, features, design decision, screenshots). The server README focuses on API, env vars and token storage, and links to the client README for the rest. | One README in the client repo only | The brief asks for a README and for two repos. A reviewer may open either repo first, so each must stand alone for its own part. |

---

## 7. Order of work

All of E06 is in sprint S3. The work runs in this order:

```
F06.04 Demo seed  (server repo)
  T06.04.01 extend seed → T06.04.02 run on production
      │   (pages now have realistic data to look at)
      ▼
F06.01 Responsive layout  (client repo)
  T06.01.01 shared layout & nav → T06.01.02 page-by-page check at 375/768/1280
      │
      ▼
F06.02 Loading, empty, error states  (client repo)
  T06.02.01 loading → T06.02.02 empty → T06.02.03 error → T06.02.04 coverage table
      │
      ▼
F06.03 Live production hardening  (both repos + host dashboards)
  T06.03.01 env checklist → T06.03.02 reload every private route → T06.03.03 live purchase
      │
      ▼
F06.05 READMEs  (both repos)
  T06.05.01 client README ─┐
  T06.05.02 server README ─┴─► T06.05.03 screenshots
      │
      ▼
F06.06 Final checks
  T06.06.01 requirement-ID script → T06.06.02 commit history check → T06.06.03 submission sheet
```

**Out-of-order note:** F06.04 (feature 4) comes first. The responsive and state checks in F06.01 and F06.02 need realistic data: a long event title shows wrapping problems, and a list of 9 events shows pagination. An empty database hides both. F06.03 comes after F06.01 and F06.02, because the live checks should run on the final client code. F06.05 comes after F06.03, because the README must contain the final, checked live links and demo logins.

**Pull requests in this epic** (branch `epic/E06-polish` in both repos):

| Repo | PR | Contains |
|---|---|---|
| Server | `E06 · F06.04 Demo seed` | T06.04.01 |
| Client | `E06 · F06.01 Responsive layout` | T06.01.01–02 |
| Client | `E06 · F06.02 Loading, empty and error states` | T06.02.01–04 |
| Both | `E06 · F06.03 Production fixes` | Only the code or config changes that T06.03.01–03 turn up (may be empty) |
| Client | `E06 · F06.05 Client README` | T06.05.01, T06.05.03 |
| Server | `E06 · F06.05 Server README` | T06.05.02 |
| Client | `E06 · F06.06 Final checks` | Evidence files and any last fixes from T06.06.01–02 |

Running the seed on production (T06.04.02) and changing host settings (T06.03.01) are done on the host websites and from the laptop, so they have no PR.

---

## 8. F06.01 — Responsive layout

**Sprint:** S3

**The story:** Tanvir usually browses events on his phone. Today the dashboard sidebar from E02 takes half his 375 px screen. The admin users table runs off the right edge, and the event filter bar squeezes into one unreadable row. After this feature, every page fits phone, tablet and desktop widths.

**User story:** "As an attendee on my phone, I want every page to fit my screen, so that I can find and book tickets without zooming or scrolling sideways."

**Feature goal:** Every page meets the checks in T06.01.02 at 375, 768 and 1280 px (R5.1, responsive part).

**Done looks like:** The table in T06.01.02 has a tick in all three width columns for every page.

### T06.01.01 — Shared layout and navigation

**Goal:** The top navigation bar and the dashboard sidebar adapt to the screen width.

**Depends on:** E02 (dashboard shell), E03 (public pages), F06.04 (demo data to look at).

**The story:** The navigation bar and the dashboard sidebar appear on almost every page. Fixing them once fixes the frame of every page.

**Technical depth:**

| Part | Below 768 px (phone) | 768 px and up (tablet, desktop) |
|---|---|---|
| Top navigation bar | Logo and a menu button. The links open in a drop-down panel. | Logo and links in one row |
| Dashboard sidebar (E02 menu per role) | Hidden. A "Menu" button opens it as a panel over the page; choosing a link closes it. | Always visible on the left. Below 1024 px it may show a narrower version. |
| Page content | Full width, 16 px side padding | Max width container, centred |

Rules for the whole app:

- Build mobile-first (ADR-E06-1). The phone layout is the default, and `md:` and `lg:` classes add the wider layouts.
- Every tap target (button or link) is at least 44 × 44 px at phone width. Smaller targets are easy to miss with a finger.
- The menu button has an accessible name ("Open menu"), and the open panel closes with the Escape key, so it also works without a mouse.

**Output / done looks like:** At 375 px, `/dashboard/attendee` shows the page content at full width and a "Menu" button. Tapping the button shows the attendee menu (Overview, My bookings). At 1280 px the sidebar is always visible.

### T06.01.02 — Page-by-page check at three widths

**Goal:** Every page passes the check at 375, 768 and 1280 px.

**Depends on:** T06.01.01.

**The story:** A page can look fine at one width and break at another, so each page is checked at each width.

**Technical depth:** A page passes at a width when:

1. there is no horizontal scroll bar on the page itself;
2. no text, button or input is cut off or overlaps another;
3. wide tables (admin users, admin payments, admin events, organizer bookings, attendee history) either scroll inside their own box or turn into one card per row on phones (cards proposed, because sideways scrolling inside a page is easy to miss);
4. forms are one column on phones;
5. images (event images, if the bonus image upload exists) never go wider than their container.

| Page | Path | 375 | 768 | 1280 | Expected layout |
|---|---|---|---|---|---|
| Events listing | `/` | ☐ | ☐ | ☐ | Cards: 1 / 2 / 3 columns. Filters collapse behind a "Filters" button on phones. |
| Event details | `/events/[id]` | ☐ | ☐ | ☐ | One column on phones; details and booking box side by side from 1024 px |
| Login, Register | `/login`, `/register` | ☐ | ☐ | ☐ | One centred form, full width on phones |
| Booking success | `/bookings/[id]/success` | ☐ | ☐ | ☐ | One centred card |
| Attendee overview | `/dashboard/attendee` | ☐ | ☐ | ☐ | Stat cards: 1 / 2 / 4 columns |
| Attendee bookings | `/dashboard/attendee/bookings` | ☐ | ☐ | ☐ | Cards on phones, table from 768 px |
| Organizer overview | `/dashboard/organizer` | ☐ | ☐ | ☐ | Stat cards plus the bar chart, which shrinks to the screen width |
| Organizer events | `/dashboard/organizer/events` | ☐ | ☐ | ☐ | Cards on phones, table from 768 px |
| New / edit event | `/dashboard/organizer/events/new`, `/dashboard/organizer/events/[id]/edit` | ☐ | ☐ | ☐ | One-column form on phones, two columns from 768 px |
| Organizer bookings | `/dashboard/organizer/bookings` | ☐ | ☐ | ☐ | Cards on phones; the check-in button stays visible |
| Admin overview | `/dashboard/admin` | ☐ | ☐ | ☐ | Stat cards plus the bar chart |
| Admin users | `/dashboard/admin/users` | ☐ | ☐ | ☐ | Cards on phones; role drop-down and block switch stay usable |
| Admin events | `/dashboard/admin/events` | ☐ | ☐ | ☐ | Cards on phones |
| Admin payments | `/dashboard/admin/payments` | ☐ | ☐ | ☐ | Cards on phones; long Stripe session IDs wrap or are shortened with the full value on hover |
| Not found | any unknown path | ☐ | ☐ | ☐ | Centred message and a link home |

The dashboard sub-page paths above follow the menus in E02 and the organizer paths in E03. If E02 or E05 used other path names, this table and T06.03.02 are updated to match the code.

**Output / done looks like:** The table above, with every box ticked, saved as `evidence/E06/AC06.01.01/run-01/checklist.md`, together with one 375 px screenshot per page.

### Acceptance criteria — F06.01

| AC ID | What must be true | How we prove it |
|---|---|---|
| AC06.01.01 | Every page in T06.01.02 passes the five checks at 375, 768 and 1280 px (R5.1, responsive part). | The ticked checklist and one screenshot per page at 375 px, saved to `evidence/E06/AC06.01.01/run-01/` with the commit ID and date. |
| AC06.01.02 | On a phone, every dashboard menu item is reachable through the "Menu" button, and the panel closes with Escape. | A short screen recording or three screenshots (closed, open, after choosing a link) saved to `evidence/E06/AC06.01.02/run-01/`. |

**Self-test:** Open the live client on your own phone. Log in as Tanvir, open "My bookings", and check that you can read everything without zooming or scrolling sideways.

---

## 9. F06.02 — Loading, empty and error states

**Sprint:** S3

**The story:** When Rima logs in for the first time, her bookings page shows an empty table header and nothing else. When the Render server is asleep, the events page stays blank for many seconds. When a request fails, some pages show nothing at all. After this feature, every data area tells the user what is happening.

**User story:** "As a user, I want to see when something is loading, when there is nothing to show, and when something went wrong, so that I never stare at a blank page wondering whether the site is broken."

**Feature goal:** Every data-loading area has all three states (R5.1, states part).

**Done looks like:** The coverage table in T06.02.04 is complete, with a screenshot of each state for each area.

### T06.02.01 — Loading states

**Goal:** Every area that waits for data shows a skeleton, and every button that sends a request shows that it is busy.

**Depends on:** F06.01.

**The story:** The Render free instance may sleep. The first request after a pause can take a long time (**to be verified**, see E00). Without a loading state the page looks broken during that wait.

**Technical depth:**

- Route-level: add `loading.js` files in `src/app` (root) and `src/app/dashboard`. Next.js shows them while a page's server-rendered part loads.
- Component-level: data fetched in the browser (for example the listing when a filter changes, or dashboard stats) shows a skeleton component of the same shape as the content: card skeletons for the event grid, row skeletons for tables, box skeletons for stat cards and the chart (ADR-E06-2).
- Buttons that send a request (Log in, Register, Book tickets, Save event, Delete, Cancel booking, Check in, role change, Block) are disabled while the request runs and show a small spinner. Disabling the button also stops a double click from sending the request twice. For "Book tickets" that matters, because two requests would hold seats twice.
- When the listing refetches after a filter change, the old results stay on screen, dimmed, until the new ones arrive. Clearing them first makes the page jump.

**Output / done looks like:** With DevTools network throttling at "Slow 4G", reloading `/` shows the card skeletons first and then the events. Clicking "Book tickets" shows a spinner, and the button stays disabled until the redirect to Stripe.

### T06.02.02 — Empty states

**Goal:** Every list that can be empty explains why it is empty and what to do next.

**Depends on:** T06.02.01.

**The story:** Rima has no bookings yet. A bare table header gives her no hint about what to do. An empty state tells her and gives her a link.

**Technical depth:** One shared empty-state component takes a title, a one-line message and an optional action link. The texts are:

| Area | Message | Action |
|---|---|---|
| Events listing, no events at all | "No upcoming events yet." | — |
| Events listing, filters match nothing | "No events match your search." | "Clear filters" (resets the URL query) |
| Attendee bookings | "You have no bookings yet." | "Browse events" → `/` |
| Organizer events | "You have not created any events yet." | "Create event" → `/dashboard/organizer/events/new` |
| Organizer bookings | "No bookings for your events yet." | — |
| Admin users (search matches nothing) | "No users match your search." | "Clear search" |
| Admin events | "No events yet." | — |
| Admin payments | "No payments yet." | — |
| Organizer and admin charts with no data | "No sales yet — the chart appears after the first paid booking." | — |

The two listing cases differ on purpose. "Nothing exists" and "your filter hides everything" need different actions.

**Output / done looks like:** Logged in as Rima before she books, "My bookings" shows "You have no bookings yet." and a "Browse events" link. Searching the listing for `zzzz` shows "No events match your search." and a "Clear filters" link.

### T06.02.03 — Error states

**Goal:** Every failed request shows a short message and a way to retry, and unknown URLs show a not-found page.

**Depends on:** T06.02.02.

**The story:** If the server is down, Tanvir should read "Could not load events. Try again." He should not see a blank page or a stack trace.

**Technical depth:**

- `src/app/error.js` (and one inside `src/app/dashboard`) catches errors thrown while rendering. It shows "Something went wrong" and a "Try again" button that re-renders the segment. It is a client component, as Next.js requires for error boundaries.
- `src/app/not-found.js` shows "Page not found" with a link to `/`. The event details page uses it when `GET /api/events/:id` returns 404.
- Data areas fetched in the browser show an inline error box with the `error` text from the server's error body (`{"error": "..."}`, from the contracts) when one exists. Otherwise they show a generic "Could not load …". Each box has a "Try again" button that repeats the request.
- Form errors: a `400` response's `details` array (`[{field, message}]`) is shown under the matching inputs, and `409` messages (for example "Not enough seats left") are shown above the submit button.
- `401` on any request → redirect to `/login?redirect=<current path>` (E01 behaviour). `403 {"error":"Account blocked"}` → log out and show the blocked message (E02 behaviour). This task only checks that both still work on every page.

**Output / done looks like:** With the server stopped, `/` shows "Could not load events." and a "Try again" button. Starting the server and pressing the button loads the events. `/events/not-a-real-id` shows the not-found page.

### T06.02.04 — Coverage table

**Goal:** A table proves that every data area has all three states.

**Depends on:** T06.02.03.

**The story:** It is easy to miss one page. A table checked line by line finds the gap.

**Technical depth:** One row per data area: the events listing, event details, booking success, the attendee overview and bookings, the organizer overview, events and bookings, and the admin overview, users, events and payments. One column per state (loading, empty, error), each with a ✓ and a screenshot file name. The booking success page has no empty state, because a booking always exists there. Its "error" state covers a failed confirm (for example Stripe says the session is not paid). That cell is marked "n/a — not a list".

**Output / done looks like:** `evidence/E06/AC06.02.01/run-01/coverage.md`, with no empty cell other than the marked "n/a" ones.

### Acceptance criteria — F06.02

| AC ID | What must be true | How we prove it |
|---|---|---|
| AC06.02.01 | Every data area shows a loading, an empty (where a list can be empty) and an error state (R5.1, states part). | The coverage table and its screenshots saved to `evidence/E06/AC06.02.01/run-01/`. |
| AC06.02.02 | Buttons that send a request are disabled while it runs, so a double click on "Book tickets" creates only one booking. | Double-click "Book tickets" with "Slow 4G" throttling. Then the admin payments and organizer bookings show one new booking, not two. Screenshots saved to `evidence/E06/AC06.02.02/run-01/`. |
| AC06.02.03 | No page ever shows a stack trace or a raw error object to the user. | Screenshots of the error states with the server stopped, saved to `evidence/E06/AC06.02.03/run-01/`. |

**Self-test:** Stop the local server and click through every menu item for each role. Every page should show a message with a "Try again" button, never a blank area.

---

## 10. F06.03 — Live production hardening

**Sprint:** S3

**The story:** Each feature was checked live once, when it merged. Nobody has checked them all together on the final code. Settings also drift: a Google origin may still list an old preview address, or the Stripe webhook secret on Render may belong to the local `stripe listen` session. After this feature, every production setting is checked against one table, and the live site passes a full reload test and a full purchase.

**User story:** "As a reviewer, I want the live site to behave exactly like the demo, so that I can test it myself without anything breaking."

**Feature goal:** All production settings are correct, every private route survives a reload on the live site, and one full purchase works live (R5.2).

**Done looks like:** The env checklist is all ticked, the reload table is all ticked, and the live purchase evidence exists.

### T06.03.01 — Production settings checklist

**Goal:** Every setting on Render, Vercel, the Google Cloud console and the Stripe dashboard matches the table below.

**Depends on:** E05 merged and deployed in both repos.

**The story:** A wrong value here breaks a feature only on the live site, and often silently. For example, a wrong `STRIPE_WEBHOOK_SECRET` makes every webhook fail its signature check.

**Technical depth:** Values are never written into this file or a README. The table names each setting and says what correct looks like.

| Where | Setting | Correct value | Used since |
|---|---|---|---|
| Render (server) | `NODE_ENV` | `production` | E00 |
| Render | `DATABASE_URL` | Neon **pooled** connection string | E00 |
| Render | `CLIENT_URL` | The Vercel production URL, `https://…`, no trailing slash | E01 |
| Render | `JWT_SECRET` | A random value of at least 32 characters, different from the local one | E01 |
| Render | `GOOGLE_CLIENT_ID` | The same client ID as the client's `NEXT_PUBLIC_GOOGLE_CLIENT_ID` | E01 |
| Render | `ADMIN_EMAIL`, `ADMIN_PASSWORD` | Admin login used by the seed (E02) | E02 |
| Render | `SEED_DEMO_PASSWORD` | Demo password for Nusrat, Tanvir and Rima (ADR-E06-3) | E06 |
| Render | `STRIPE_SECRET_KEY` | A **test** key, starting `sk_test_` | E04 |
| Render | `STRIPE_WEBHOOK_SECRET` | The signing secret of the **production** endpoint below (starts `whsec_`), not the one printed by `stripe listen` | E04 |
| Render | `STRIPE_CURRENCY` | `bdt`, or `usd` if `bdt` was not supported (decided in E04) | E04 |
| Render | Build command | `npm ci && npx prisma generate && npx prisma migrate deploy` | E01 |
| Render | Health check path | `/api/health` | E00 |
| Vercel (client) | `API_URL` | The Render URL, `https://…`, no trailing slash, set before the build | E00 |
| Vercel | `NEXT_PUBLIC_GOOGLE_CLIENT_ID` | Same value as the server's `GOOGLE_CLIENT_ID` | E01 |
| Google Cloud console | Authorized JavaScript origins | `http://localhost:3000` and the Vercel production URL. Preview URLs are not listed, so Google login is tested only on production and locally. | E01 |
| Stripe dashboard (test mode) | Webhook endpoint URL | `https://<server-host>/api/payments/webhook`, straight to Render, not through Vercel (E04) | E04 |
| Stripe dashboard | Webhook events | `checkout.session.completed` and `checkout.session.expired` | E04 |

After any change to a Vercel variable, redeploy the client, because rewrites and `NEXT_PUBLIC_` values are fixed at build time (E00). After any change to a Render variable, Render restarts the service.

**Output / done looks like:** The table with a ✓ in a new "checked" column and the date, saved to `evidence/E06/AC06.03.01/run-01/settings-checklist.md`. No secret value appears in it.

### T06.03.02 — Reload every private route on the live site

**Goal:** Pressing F5 on any private route, while logged in, shows that same page again.

**Depends on:** T06.03.01, F06.04 (demo users to log in with).

**The story:** On some hosts, reloading a client-side route returns a 404 or loses the login. The brief names this exact case (R5.2). Our setup avoids it in two ways. Next.js on Vercel renders every route on the server, so a reload is a normal page request. And the `token` cookie belongs to the client domain through the `/api/*` rewrite (ADR-E00-5, E01), so the Next.js middleware can see it on reload. This task proves both on the live site.

**Technical depth:** Log in as the role in the table, open the route through the app, press F5, and check that the same page shows with its data. Then, logged out, open the same URL directly. It must redirect to `/login?redirect=<that path>`, and logging in must return to it (R2.4, from E01).

| Private route | Log in as | Reload shows same page | Logged-out visit → login → back |
|---|---|---|---|
| `/dashboard` (redirects by role) | each role | ☐ | ☐ |
| `/dashboard/attendee` | Tanvir | ☐ | ☐ |
| `/dashboard/attendee/bookings` | Tanvir | ☐ | ☐ |
| `/bookings/[id]/success?session_id=…` (Tanvir's booking) | Tanvir | ☐ (shows `PAID` again, no second payment row) | ☐ |
| `/dashboard/organizer` | Nusrat | ☐ | ☐ |
| `/dashboard/organizer/events` | Nusrat | ☐ | ☐ |
| `/dashboard/organizer/events/new` | Nusrat | ☐ | ☐ |
| `/dashboard/organizer/events/[id]/edit` (Dhaka Tech Fest 2026) | Nusrat | ☐ | ☐ |
| `/dashboard/organizer/bookings` | Nusrat | ☐ | ☐ |
| `/dashboard/admin` | admin | ☐ | ☐ |
| `/dashboard/admin/users` | admin | ☐ | ☐ |
| `/dashboard/admin/events` | admin | ☐ | ☐ |
| `/dashboard/admin/payments` | admin | ☐ | ☐ |

The success-page reload matters most. It calls `POST /api/bookings/:id/confirm` again, and that must be safe because `markBookingPaid` is idempotent (E04). Also check one wrong-role case: Tanvir opening `/dashboard/admin/users` is sent to `/dashboard/attendee` (E02).

**Output / done looks like:** The ticked table, plus a screenshot of one reloaded page per role with the browser address bar visible, saved to `evidence/E06/AC06.03.02/run-01/`.

### T06.03.03 — One full live purchase

**Goal:** The whole flow works on the live sites with the real Stripe test-mode webhook.

**Depends on:** T06.03.02.

**The story:** Each part of the flow was tested on its own, and the webhook was mostly tested through `stripe listen` on the laptop. This is the first run of the whole chain on production.

**Technical depth:** On the live client:

1. Log out. On `/`, search "Dhaka", open "Dhaka Tech Fest 2026", and choose 2 tickets.
2. Click "Book tickets". You are sent to `/login?redirect=/events/<id>`.
3. Log in as Tanvir. You return to the event page.
4. Book 2 tickets and pay with `4242 4242 4242 4242` (any future date, any CVC).
5. The success page shows `PAID`. The event shows 2 fewer seats.
6. In the Stripe dashboard, under the webhook endpoint, the `checkout.session.completed` event shows a `200` response.
7. Nusrat's overview shows the new tickets and revenue. The admin's payments page shows the payment.

The seed (F06.04) may already contain a booking for Tanvir. In that case the exact counts differ from the running example, so record the before and after numbers instead of expecting 100 → 98.

**Output / done looks like:** Screenshots of steps 2, 5, 6 and 7, with the before and after seat counts, saved to `evidence/E06/AC06.03.03/run-01/`.

### Acceptance criteria — F06.03

| AC ID | What must be true | How we prove it |
|---|---|---|
| AC06.03.01 | Every production setting matches the checklist, and no secret appears in any repo or evidence file. | The ticked settings checklist saved to `evidence/E06/AC06.03.01/run-01/`. `git grep -n "sk_test_\|whsec_"` shows only placeholder values in `.env.example`; output saved there too. |
| AC06.03.02 | Every private route in T06.03.02 survives a reload on the live site, and logged-out visits redirect to login and back (R5.2). | The ticked table and screenshots saved to `evidence/E06/AC06.03.02/run-01/`. |
| AC06.03.03 | A full purchase works on the live sites, and Stripe's webhook to Render returns 200 (R5.2, both live). | Screenshots and before/after seat counts saved to `evidence/E06/AC06.03.03/run-01/`. |

**Self-test:** In a private browser window, paste the live link to `/dashboard/organizer/events` directly. You should land on login, and after logging in as Nusrat you should be back on that exact page.

---

## 11. F06.04 — Demo seed

**Sprint:** S3 (done first, see section 7)

**The story:** The live database holds only the admin from E02 and whatever was created during testing. A reviewer needs a login for each role and a listing with enough events to try search, filters, sorting and pagination. After this feature, `npm run seed` creates all of that, and running it again changes nothing.

**User story:** "As a reviewer, I want ready-made accounts for every role and realistic events, so that I can test the whole app in a few minutes."

**Feature goal:** A repeatable seed that creates the running-example people and events on any database.

**Done looks like:** Running `npm run seed` twice prints the same summary both times, and the live listing shows the demo events.

### T06.04.01 — Extend the seed

**Goal:** `prisma/seed.js` creates the admin, the demo users and the demo events with upserts.

**Depends on:** E02 (admin seed), E03 (events table), E04 (bookings and payments tables).

**The story:** E02's seed only creates the admin. The running example needs Nusrat, Tanvir, Rima and "Dhaka Tech Fest 2026".

**Technical depth:**

Users (all passwords come from env vars, ADR-E06-3; passwords are hashed with the same bcryptjs cost 10 as registration, E01):

| Name | Email | Role | Password from |
|---|---|---|---|
| Admin | value of `ADMIN_EMAIL` (`admin@eventtickets.test`) | `ADMIN` | `ADMIN_PASSWORD` |
| Nusrat | `nusrat@eventtickets.test` | `ORGANIZER` | `SEED_DEMO_PASSWORD` |
| Tanvir | `tanvir@eventtickets.test` | `ATTENDEE` | `SEED_DEMO_PASSWORD` |
| Rima | `rima@eventtickets.test` | `ATTENDEE` | `SEED_DEMO_PASSWORD` |

Events, all organised by Nusrat, all in the future, covering every `EventCategory` so the category filter has something to show:

| Title | Category | City | Seats | Price |
|---|---|---|---|---|
| Dhaka Tech Fest 2026 | `TECH` | Dhaka | 100 | 500 BDT (`price_minor` 50000) |
| 5–8 more events | `MUSIC`, `SPORTS`, `EDUCATION`, `BUSINESS`, `OTHER` and a second `TECH` | Dhaka, Chattogram, Sylhet | 30–500 | 200–2,000 BDT |

That makes 6 to 9 events in total. With the listing's default `limit` of 9 (E03), 9 events fill exactly one page. To show pagination, the reviewer uses a smaller `limit` or a filter. Whether to seed 10 events to force a second page is decided while writing the seed.

Rules:

- Users are upserted by `email`. Events are upserted by a fixed seed key: title plus organizer. Running twice never duplicates anything.
- The upsert **does not reset** `available_seats` on an existing event. Resetting it would undo real bookings made by reviewers and break the rule that seats equal total minus held and sold.
- The seed creates **no** bookings or payments. A payment row must come from a real Stripe verification (E04). A fake one would show up in the admin payments page as if Stripe had confirmed it.
- If any required env var is missing, the seed stops with the variable's name, the same way the server does (E00).
- At the end it prints a summary: users created or updated, events created or updated.

**Output / done looks like:**

```bash
npm run seed
# Seed done: users 4 (4 created, 0 updated), events 7 (7 created, 0 updated)
npm run seed
# Seed done: users 4 (0 created, 4 updated), events 7 (0 created, 7 updated)
```

### T06.04.02 — Run the seed on production

**Goal:** The live database holds the demo users and events.

**Depends on:** T06.04.01 merged.

**The story:** The reviewer uses the live site, so the demo data must be in the Neon production database.

**Technical depth:** Run the seed once against production. Either use Render's shell, if the free plan offers it (**to be verified**), or run it from the laptop with the production `DATABASE_URL` and the seed env vars set only for that one command, never saved to `.env`. Then log in on the live client with each of the four accounts.

**Output / done looks like:** The seed summary, with no connection string in it, and four screenshots of each account's dashboard on the live site, saved to `evidence/E06/AC06.04.02/run-01/`.

### Acceptance criteria — F06.04

| AC ID | What must be true | How we prove it |
|---|---|---|
| AC06.04.01 | Running the seed twice gives the same data: no duplicates, no seat reset, no bookings or payments created. | Both summaries, plus `SELECT count(*) FROM users;` and `SELECT title, available_seats FROM events;` after each run, saved to `evidence/E06/AC06.04.01/run-01/`. |
| AC06.04.02 | Each demo account logs in on the live site and lands on its own dashboard. | Four screenshots saved to `evidence/E06/AC06.04.02/run-01/`. |
| AC06.04.03 | No password appears in `seed.js` or anywhere in the code. | `git grep -n "SEED_DEMO_PASSWORD\|ADMIN_PASSWORD"` shows only env reads and `.env.example`; output saved to `evidence/E06/AC06.04.03/run-01/`. |

**Self-test:** On a local database, book 1 ticket as Rima, run the seed again, and check that the event's seat count did not jump back up.

---

## 12. F06.05 — READMEs

**Sprint:** S3

**The story:** Both READMEs are one-line stubs with two links. The brief lists exactly what the README must cover (R5.4), and asks us to explain where the token is stored and why (R2.5). After this feature, each repo's front page answers those questions.

**User story:** "As a reviewer, I want each repo's README to tell me what the project is, how to log in and why it was built this way, so that I can judge it without asking."

**Feature goal:** Full READMEs in both repos that cover every R5.4 item and R2.5.

**Done looks like:** Each heading in the two outlines below exists on GitHub with real content.

### T06.05.01 — Client README

**Goal:** The client repo's `README.md` is the main project README.

**Depends on:** F06.03, F06.04 (final live links and demo logins).

**The story:** Most reviewers open the client repo first, because its live link is the one they click.

**Technical depth:** The outline below maps each heading to the brief. The text is written in simple English, and each section stays short.

| Heading | Content | Brief item |
|---|---|---|
| Event Tickets | One-line description and the topic-and-roles line: "Event tickets — Attendee, Organizer, Admin" | R5.4 |
| Live links | Client URL, server health URL, link to the server repo | R5.4 |
| Test logins | Table of the four demo accounts with their passwords, and the Stripe test card `4242 4242 4242 4242`. A note says these are demo-only accounts on a test-mode project, and that their passwords are used nowhere else. | R5.4 (admin login) |
| The problem | Organizers need to sell a fixed number of seats online without selling the same seat twice; attendees need to find events and pay safely | R5.4 |
| Roles | What each role can do, as a short table | R5.4 |
| Features | Bullet list grouped by area: auth, dashboards, events, booking and payment | R5.4 |
| Tech stack | Next.js (App Router, JavaScript, Tailwind), Express, PostgreSQL with Prisma, Stripe (test mode), Vercel, Render, Neon, GitHub Actions | R5.4 |
| Where the token is stored and why | The JWT is in an httpOnly cookie named `token` on the client domain, through the `/api/*` rewrite. Why: page JavaScript cannot read an httpOnly cookie, so an XSS bug cannot steal it (unlike localStorage). `sameSite=lax` and JSON-only bodies reduce CSRF. Because the cookie is on the client domain, the Next.js middleware sees it on reload, so private pages survive F5 on the live site. | R2.5 |
| Design decision | **Hold seats when the booking is created, not after payment** (ADR-E04): one conditional `UPDATE … WHERE available_seats >= qty` makes overselling impossible, and holds are released on cancel or expiry. The alternative, decrementing after payment, can let two people pay for the last seat. | R5.4 |
| Screenshots | Listing, event details, attendee history, organizer overview with chart, admin payments (T06.05.03) | — |
| Run locally | Prerequisites (Node 24, a PostgreSQL URL, Stripe CLI), steps, and the env var table for the client (`API_URL`, `NEXT_PUBLIC_GOOGLE_CLIENT_ID`) with fake values | R2.5 (env part) |
| Note for reviewers | The free server may sleep; the first request can take a while (delay **to be verified**, E00) | — |

**Output / done looks like:** The README renders on GitHub with every heading above, and every link in it opens.

### T06.05.02 — Server README

**Goal:** The server repo's `README.md` explains the API and its setup, and links to the client README for the rest.

**Depends on:** T06.05.01.

**The story:** A reviewer who opens the server repo first must still find the live links, the logins and the token explanation (ADR-E06-5).

**Technical depth:**

| Heading | Content | Brief item |
|---|---|---|
| Event Tickets — Server | One line, topic and roles, link to the client README | R5.4 |
| Live links | Server health URL, client URL | R5.4 |
| Test logins | Same table as the client README (or a link to it) | R5.4 |
| Tech stack | Express, Prisma, PostgreSQL (Neon), Stripe, Vitest + Supertest, Render | R5.4 |
| API overview | Table of every route from E01–E05 with method, path, who may call it (public / logged in / role) and a one-line purpose | R5.4 (features) |
| Auth and token storage | Same explanation as the client README, plus how `verifyToken` reads the role from the database on every request, so role changes and blocks apply at once | R2.5 |
| Business rule: no overselling | Short version of the design decision, the status flow table from E04, and how the concurrency tests prove it | R5.4 (design decision) |
| Environment variables | Table of every server variable from T06.03.01, with fake example values; real values live only in Render and in the local `.env` | R2.5 |
| Run locally | `npm ci`, `npx prisma migrate deploy`, `npm run seed`, `npm run dev`, `stripe listen --forward-to localhost:5000/api/payments/webhook` | — |
| Tests | `npm test`, and what the test suite covers | — |

**Output / done looks like:** The README renders on GitHub with every heading above, and the API table lists every route in the contracts of E01–E05.

### T06.05.03 — Screenshots

**Goal:** The client README shows five screenshots of the live site.

**Depends on:** T06.05.01.

**The story:** A reviewer can see what the app looks like before clicking the link, and can still see it if the free server is asleep.

**Technical depth:** Screenshots are taken from the live site at 1280 px, plus one at 375 px to show the responsive layout. They are saved under `docs/screenshots/` in the client repo as compressed PNG or WebP files, each below about 300 KB, so the repo stays small.

**Output / done looks like:** Five or six images visible in the README on GitHub.

### Acceptance criteria — F06.05

| AC ID | What must be true | How we prove it |
|---|---|---|
| AC06.05.01 | The client README covers the problem, roles, features, tech stack, live links, admin login and one design decision with its reason (R5.4). | A checklist of the seven R5.4 items, each ticked with the heading that covers it, plus the README commit ID, saved to `evidence/E06/AC06.05.01/run-01/`. |
| AC06.05.02 | Both READMEs explain where the token is stored and why, and state that secrets live in env vars (R2.5). | Links to the two sections, with the commit IDs, saved to `evidence/E06/AC06.05.02/run-01/`. |
| AC06.05.03 | Every link in both READMEs opens. | A list of each link with the HTTP status or "opened in browser", saved to `evidence/E06/AC06.05.03/run-01/`. |

**Self-test:** Ask someone who has not seen the project to read only the client README for two minutes. Then ask them which role can check attendees in, and where the login token is kept. They should be able to answer both.

---

## 13. F06.06 — Final checks

**Sprint:** S3

**The story:** Everything is built and documented. Before filling the submission form, three things need proof: that every brief requirement is covered, that the commit history is not one giant commit, and that every item the form asks for is ready in one place.

**User story:** "As the candidate, I want one last check against the brief, so that nothing mandatory is missing when I submit."

**Feature goal:** Proof that the brief is covered and a ready-to-paste submission sheet.

**Done looks like:** The ID script prints no `MISSING`, and the submission sheet has every item filled.

### T06.06.01 — Run the requirement-ID script

**Goal:** Every requirement ID from the epic index appears in an epic file's acceptance criteria.

**Depends on:** F06.05.

**The story:** The epic writing rules (section 7) say to check coverage with a script, not by eye.

**Technical depth:** Run the script from [README.md](README.md), section 5, in the client repo root. It checks that each of the 21 IDs (R1.1 to R5.4) appears in at least one `docs/epics/E0*.md` file. A file mention is not the same as working software. So for each ID, also look up the AC that covers it and confirm that the AC's evidence folder exists.

**Output / done looks like:**

```bash
# from the client repo root
# (script from docs/epics/README.md, section 5)
ok      R1.1
ok      R1.2
...
ok      R5.4
```

There are 21 `ok` lines and no `MISSING` line.

### T06.06.02 — Commit history check

**Goal:** Both repos show a meaningful commit history (R5.3, from E00, checked again at the end).

**Depends on:** T06.06.01.

**The story:** The brief rejects "one giant commit". Our merge-commit policy (ADR-E00-6) should have kept every small commit. This task proves it.

**Technical depth:** Run `git log --oneline main | wc -l` and `git log --merges --oneline main` in each repo. Each repo should show many small commits with clear messages and one merge commit per PR, epics E00 to E06. Any commit message that says only "fix" or "update" is left as it is. Rewriting `main`'s history is not allowed (force push is off, E00).

**Output / done looks like:** Both commands' output for both repos saved to `evidence/E06/AC06.06.02/run-01/`.

### T06.06.03 — Submission sheet

**Goal:** One file holds everything the submission form asks for.

**Depends on:** T06.06.02.

**The story:** At 11 PM on the deadline day nobody should be hunting for a link.

**Technical depth:** A file outside both repos (it will hold the video links, which are added in S4) with these fields, taken from the brief's "What to submit" list:

| Field | Value |
|---|---|
| Live client link | Vercel URL |
| Live server link | Render URL (health route) |
| Client repo | `https://github.com/istiak133/Event_tickets` |
| Server repo | `https://github.com/istiak133/Event_tickets-server` |
| Test logins | Admin, Nusrat (organizer), Tanvir (attendee) with their demo passwords |
| Topic and roles, one line | "Event tickets — Attendee, Organizer, Admin" |
| Video 1 (theory) link | Filled in S4 |
| Video 2 (hands-on) link | Filled in S4 |

**Output / done looks like:** The sheet with every field filled except the two video links.

### Acceptance criteria — F06.06

| AC ID | What must be true | How we prove it |
|---|---|---|
| AC06.06.01 | The requirement-ID script prints `ok` for all 21 IDs and no `MISSING` line, and each ID's AC has an evidence folder. | Script output plus the ID → AC → evidence-folder list saved to `evidence/E06/AC06.06.01/run-01/`. |
| AC06.06.02 | Both repos have a history of many small commits joined by merge commits, with no single giant commit (R5.3, final check). | The `git log` output for both repos saved to `evidence/E06/AC06.06.02/run-01/`. |
| AC06.06.03 | Every non-video field of the submission sheet is filled and every link in it opens. | The sheet (with demo passwords only, no real secrets) saved to `evidence/E06/AC06.06.03/run-01/`. |

**Self-test:** Open each link in the submission sheet in a private browser window. Each must open without you being logged in to GitHub or Vercel.

---

## 14. Epic exit checklist

- [ ] All ACs from AC06.01.01 to AC06.06.03 pass, with evidence saved
- [ ] ADR-E06-1 to ADR-E06-5 written in `docs/adr/`
- [ ] CI green on `main` in both repos
- [ ] Both READMEs complete (F06.05)
- [ ] Section 5 shows no placeholder left except the deliberate ones (Stripe test mode, Render sleep)
- [ ] Demo works: the full live purchase in T06.03.03, done again on the final deployment
- [ ] `epic/E06-polish` deleted in both repos, after its last PR merges

---

## 15. After the last epic: videos, submission and bonus

There is no next epic. The software is finished, and three things remain. They are planned here so that the story ends in one place.

### 15.1 The two teaching videos (Hiring Task 2), sprint S4

The brief asks for two videos, each 8 to 12 minutes, taught in Bangla with code and technical terms in English. Both are about **one concept from our own project**. Screen and clear voice are mandatory; a face camera is strongly encouraged. They are uploaded as unlisted YouTube videos or as Google Drive files with open view access.

**Proposed concept for both videos:** the seat hold and the no-overselling rule from E04. It is our project's design decision (README) and its hardest technical part, and it is something we can explain line by line.

| Video | What it must show (from the brief) | Plan using our project |
|---|---|---|
| Video 1 — Theory | What the concept is and how it works · why it matters in real development · how and why we used it · **at least one real-life analogy or practical example** | What a race condition is. Why "read the seats, then write the seats" breaks when Tanvir and Rima click at once. How one conditional `UPDATE` plus a CHECK constraint fixes it. Why we hold seats at booking time and release them on expiry. The rush case from the running example (3 seats left, two people want 2). |
| Video 2 — Hands-on | Step-by-step coding · explanation of code and decisions · how the parts work together · common beginner mistakes and how to avoid them | Live-code the hold in `POST /api/bookings`: the transaction, the conditional update, the 409 when it fails. Then the concurrency test showing one 201 and one 409. Then how `markBookingPaid` and the webhook use it. Beginner mistakes: reading then writing in two queries, keeping a DB transaction open during the Stripe call, and trusting the success redirect without verifying on the server. |

Note: the epic files follow the rule "no analogies". **The videos are different.** The brief requires at least one real-life analogy in Video 1, so prepare one on purpose before recording.

Recording checklist: 8–12 minutes each; Bangla speech, English code and terms; screen and voice clear; facecam on; links set to unlisted or "anyone with the link can view"; links opened in a private window to confirm access. Links without view access are not reviewed.

### 15.2 Submission, sprint S4

Before **24 December 2026, 11:59 PM**, fill the form linked in the brief using the submission sheet from T06.06.03, with the two video links added:

1. GitHub and live links: live client link, live server link, client and server repo links, test logins for each role, and the topic and roles in one line.
2. The two video links.

The brief says copied projects, reused videos and group work are disqualified. Everything submitted must be our own work, and we must be able to explain any file, function or decision in it.

### 15.3 Optional bonus work

Only if the videos are recorded and time is left before the deadline. Each item would go on a new branch with its own PR and CI, like every other change:

| Bonus | Short plan |
|---|---|
| Downloadable PDF ticket or receipt | A button on a `PAID` booking that downloads a PDF with the event, quantity, total and booking ID |
| Email on payment | Send a confirmation email from `markBookingPaid`, after the transaction commits, so a mail failure never blocks the payment |
| TanStack Query | Replace hand-written fetch-and-state code on dashboard pages with cached queries |

What stays and gets reused: everything. After E06, the repos, CI, protected `main` branches, both live sites, the seed and the READMEs are the final submitted project.
