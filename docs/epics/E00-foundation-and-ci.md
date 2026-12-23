# E00 — Foundation and CI

| Field | Value |
|---|---|
| Epic ID | E00 |
| Owner | Both repos: `istiak133/Event_tickets` (client) and `istiak133/Event_tickets-server` (server) |
| Depends on | Nothing. This is the first epic. |
| Sprint | S1 (23 December 2026, first part) |
| Features | F00.01 Repositories and workflow rules · F00.02 Server skeleton · F00.03 Client skeleton · F00.04 CI and branch protection · F00.05 Walking-skeleton deployment |
| Release gate | Nothing from E01 onward starts until the live health check (AC00.05.01) passes and `main` is protected in both repos (AC00.04.02). |
| Brief items | R2.5 (environment-variable part only), R5.2 (skeleton only), R5.3 |
| Source documents | `_Web Instructor Trainee.pdf`, `epic-writing-rules.md`, [README.md](README.md) (the epic index) |

---

## 1. The story so far

Nusrat is an organizer. She wants to sell 100 tickets for "Dhaka Tech Fest 2026" at 500 BDT each. Tanvir and Rima want to buy them. Today none of this is possible, because there is no software at all.

What exists right now:

- An empty public GitHub repo, `istiak133/Event_tickets`, with no commits and no `main` branch.
- A local folder, `Event_tickets`, linked to that repo. It holds the hiring brief PDF and these epic files.
- No server repo, no database, no live website and no CI.

No earlier epic exists. This one lays the ground every later epic stands on.

---

## 2. What this epic is about

### The problem

If we start building login or tickets straight away, three things go wrong. Code lands on `main` without anyone checking it builds. We find out on the last evening that the live site cannot reach the server. And the commit history becomes one giant commit, which the brief rejects (R5.3).

### Why now

Every later epic pushes code through a pull request, needs CI to turn green, and must work on the live site. Those three things must exist before the first real feature. Deploying a tiny "hello world" now costs about an hour. Deploying a full app for the first time at the deadline can cost the whole submission.

### What we will solve

1. Create the second repo, `Event_tickets-server`, and give both repos a `main` branch.
2. Set both repos to allow merge commits only, and to keep branches after merging.
3. Build a minimal Express server with one route, `GET /api/health`, that also checks the database connection.
4. Build a minimal Next.js client whose home page calls that route and shows the result.
5. Add a CI pipeline to each repo that lints, builds and tests every pull request.
6. Protect `main` so only a pull request with green CI can change it, for the owner too.
7. Deploy the server, the client and a database, so both live links work from day one.

### What we will NOT do

| Not in E00 | Done in |
|---|---|
| Users, passwords, Google login, JWT | E01 — [E01-auth-and-jwt.md](E01-auth-and-jwt.md) |
| Role dashboards and the admin user list | E02 — [E02-roles-and-admin.md](E02-roles-and-admin.md) |
| Events, search, filter, sort, pagination | E03 — [E03-events-crud-and-listing.md](E03-events-crud-and-listing.md) |
| Bookings, seats, Stripe | E04 — [E04-booking-and-payment.md](E04-booking-and-payment.md) |
| Stats and payment history | E05 — [E05-dashboards-and-history.md](E05-dashboards-and-history.md) |
| Responsive layout, loading, empty and error states, final README | E06 — [E06-polish-and-submission.md](E06-polish-and-submission.md) |

---

## 3. Epic goal and what "done" looks like

**Goal:** Two repos exist, each with a protected `main` branch and a CI pipeline. A hello-world client and server are live on the internet and talk to each other and to the database.

**Done looks like:**

1. `curl https://<server-host>/api/health` prints `{"status":"ok","db":"up"}` with HTTP status 200.
2. Opening `https://<client-host>/` in a browser shows the text `Server: ok · Database: up`.
3. `git push origin main` from a local clone is rejected with a "protected branch" error, in both repos.
4. A pull request whose test fails shows a red check, and its Merge button is disabled.
5. A pull request with green checks merges as a merge commit, and `git log --merges --oneline -1` on `main` shows it.
6. `git check-ignore .env` prints `.env` in both repos, so secrets can never be committed.

---

## 4. Before you start, learn these

Each concept below only uses ideas from the rows above it.

| Concept | Plain meaning | Needed by |
|---|---|---|
| Repository (repo) | A folder whose full change history is tracked by Git. GitHub stores a copy online. | T00.01.01 |
| Commit | One saved snapshot of changes, with a message saying what changed and why. | T00.01.02 |
| Branch | A named line of commits. `main` is the line that represents the real, working project. | T00.01.02 |
| Pull request (PR) | A request on GitHub to merge the commits of one branch into another (here, always into `main`). People and CI check it before it merges. | T00.01.04 |
| Merge commit | A special commit with two parents that joins a branch into `main` and keeps every original commit. A squash merge instead squeezes all the branch's commits into one new commit, so the branch's own commits are no longer part of `main`'s history. | T00.01.03 |
| Environment variable | A named value given to a program from outside its code, for example `DATABASE_URL=postgresql://...`. Secrets live here, never in code. | T00.02.03 |
| `.env` file and `.gitignore` | `.env` holds environment variables for local development. `.gitignore` lists files Git must never track; `.env` is always on it. A committed `.env.example` shows the variable names with fake values. | T00.02.03 |
| Express | A Node.js library for building an HTTP server. You declare routes, and each route has a handler function. | T00.02.02 |
| Route and handler | A route is a method plus a path, such as `GET /api/health`. The handler is the function that runs for it and sends the response. | T00.02.02 |
| Health endpoint | A route that only reports whether the server and its dependencies (here, the database) are working. Hosts and humans call it to check the service. | T00.02.02 |
| PostgreSQL | A relational database: data lives in tables with fixed columns, and SQL is the language to read and change it. | T00.02.04 |
| Connection string | One line that tells a program how to reach a database: `postgresql://user:password@host:5432/dbname?sslmode=require`. It contains a password, so it is a secret. | T00.02.04 |
| ORM and Prisma | An ORM (object-relational mapper) lets code read and write tables with function calls instead of hand-written SQL. Prisma is the ORM we use. Its `schema.prisma` file describes tables, and `prisma generate` builds the client code. | T00.02.04 |
| Automated test | Code that calls our code and checks the result, for example "GET /api/health returns 200". Vitest runs the tests; Supertest sends HTTP requests to the Express app without opening a real port. | T00.02.05 |
| Next.js App Router | The Next.js way of building pages: each folder under `src/app` is a URL path, and its `page.js` file is the page shown at that path. | T00.03.01 |
| Rewrite (proxy) | A Next.js rule that sends a request for one path to another address and returns the answer, while the browser still sees the original address. Example: the browser calls `/api/health` on the client's domain, and Next.js forwards it to the server. | T00.03.02 |
| CI (continuous integration) | A machine that runs lint, build and tests automatically on every push and PR. | T00.04.01 |
| GitHub Actions workflow, job, step | A workflow is a YAML file in `.github/workflows/`. It contains jobs (each runs on a fresh virtual machine), and each job contains steps (single commands). | T00.04.01 |
| Status check | The pass or fail result a CI job reports on a PR. | T00.04.03 |
| Branch protection | GitHub rules on a branch, for example "only through a PR" and "these status checks must pass". | T00.04.03 |
| Deployment and hosting | Deployment copies the code to a machine on the internet (the host) and starts it there. Vercel hosts the Next.js client, Render hosts the Express server, Neon hosts PostgreSQL. | T00.05.01 |
| Walking skeleton | The thinnest version of the whole system that runs end to end (browser → client → server → database) and is deployed. Real features are added to it later. | F00.05 |

---

## 5. What is real and what is a placeholder

| Part | What it is in E00 | Becomes real in |
|---|---|---|
| Home page | One line of text showing the health result | E03 (the events listing becomes the home page) |
| `GET /api/health` | Real, and it stays forever | — (kept as is) |
| Prisma schema | Has the database connection but no tables | E01 (first table: `users`) |
| Database migrations | None yet | E01 (first migration creates `users`) |
| Server tests | One test for the health route | Each epic adds its own tests |
| Rewrite proxy `/api/*` | Forwards the health request only | E01 (the auth cookie travels through it; ADR-E01 decides) |
| README in each repo | One title line | E06 (full README with every R5.4 item) |
| Live sites | Show only the health line | Grow with every merged PR |

---

## 6. Decisions to make (ADRs)

An ADR (Architecture Decision Record) is a short file in `docs/adr/` that records the problem, the options considered, the choice and its consequences. Every choice below is **proposed, decided in an ADR** during this epic.

| ADR ID | Decision | Proposed choice | Main alternative | Why |
|---|---|---|---|---|
| ADR-E00-1 | Programming language | JavaScript (ES modules) in both repos | TypeScript | We must explain every line in the interview and finish in about 36 hours. TypeScript adds type syntax to explain and set up. Prisma still gives editor hints in JavaScript. |
| ADR-E00-2 | Database host | Neon (hosted PostgreSQL, free tier) | Supabase, or Render PostgreSQL | Neon gives a plain PostgreSQL connection string, which is all Prisma needs. Free-tier limits are **to be verified** at signup. |
| ADR-E00-3 | Server host | Render (web service, free tier) | Railway, Fly.io | Render runs `node src/server.js` from a GitHub repo with no Docker file. A free instance sleeps when idle, so the first request after a pause is slow. The exact delay is **to be verified**. |
| ADR-E00-4 | Client host | Vercel | Netlify | Vercel is made by the Next.js team, and it handles App Router pages and rewrites with no extra setup. |
| ADR-E00-5 | How the browser reaches the server | Through a Next.js rewrite: the browser calls `/api/*` on the client's own domain, and Next.js forwards it to the server | The browser calls the server's domain directly, with CORS enabled | With the rewrite, the browser sees one domain. That avoids CORS setup and lets E01 keep the login cookie on the client's domain, so private pages survive a reload (R5.2). E01 confirms this with the real cookie. |
| ADR-E00-6 | How PRs merge | Merge commits only; squash and rebase merges disabled; branches kept after merge | Squash merge | We reuse one branch for many PRs per epic. After a squash merge, the next PR from that branch shows the old commits again and conflicts. Merge commits also keep the commit history the brief asks for (R5.3). |
| ADR-E00-7 | Test tools | Vitest + Supertest | Jest + Supertest | Vitest runs ES modules without extra configuration; Jest needs extra setup for them. |
| ADR-E00-8 | Styling | Tailwind CSS (an option in the Next.js installer) | Plain CSS modules | Responsive classes such as `md:grid-cols-2` make R5.1 (mobile, tablet, desktop) quick to build and easy to read. |

---

## 7. Order of work

All of E00 is in sprint S1. The work runs in this order:

```
F00.01 Repositories and workflow rules
  T00.01.01 create server repo
  T00.01.02 first commit on main (both repos)
  T00.01.03 merge settings (both repos)
  T00.01.04 epic branch (both repos)
      │
      ├──► F00.02 Server skeleton                   (server repo)
      │      T00.02.01 → T00.02.02 → T00.02.03 → T00.02.04 → T00.02.05
      │
      └──► F00.03 Client skeleton                   (client repo)
             T00.03.01 → T00.03.02 → T00.03.03
                     │
                     ▼
F00.04 CI and branch protection
  T00.04.01 server workflow ─┐
  T00.04.02 client workflow ─┴─► first PR in each repo runs CI ─► T00.04.03 protect main
                     │
                     ▼
F00.05 Walking-skeleton deployment
  T00.05.01 database → T00.05.02 server → T00.05.03 client → T00.05.04 live check
```

**Out-of-order note:** T00.04.01 and T00.04.02 (the workflows) are committed in the same PRs as the skeletons. They are listed under F00.04 because they belong to CI. T00.04.03 must come after those PRs, because GitHub lets you mark a check as required only after it has run at least once.

**Pull requests in this epic:**

| Repo | PR | Contains |
|---|---|---|
| Client | `E00 · F00.01 Epic plan` | `docs/epics/` (the index and this file) |
| Server | `E00 · F00.02 Server skeleton and CI` | T00.02.01–05 and T00.04.01 |
| Client | `E00 · F00.03 Client skeleton and CI` | T00.03.01–03 and T00.04.02 |
| Both | `E00 · F00.05 Deploy settings` | Any config changes needed by the hosts (may be empty if none) |

T00.04.03 (branch protection) and the host setup are done in GitHub and on the host websites, so they have no PR.

---

## 8. F00.01 — Repositories and workflow rules

**Sprint:** S1

**The story:** Right now only the client repo exists, and it has no commits. GitHub cannot open a pull request into a branch that does not exist, and our plan needs two repos. After this feature, both repos have a `main` branch, merge commits are the only way to merge, and both have an `epic/E00-foundation` branch ready for work.

**User story:** "As the developer, I want two repos with a clear branch and merge policy, so that every change reaches `main` through a reviewed PR and the history stays readable."

**Feature goal:** Both repos are ready to receive pull requests under the rules in section 8 of the [epic index](README.md).

**Done looks like:** `gh repo view` shows both repos as public with `main` as the default branch, and the merge settings match AC00.01.02.

### T00.01.01 — Create the server repo

**Goal:** `istiak133/Event_tickets-server` exists, is public, and is cloned next to the client folder.

**Depends on:** nothing.

**The story:** The brief asks for separate public repos for client and server (R5.3). The client repo exists; the server repo does not.

**Technical depth:** The repo is public from the start, because the brief asks for public repos and the commit history must be visible. The local folder lives beside the client folder, not inside it, so the two Git histories never mix:

```
~/Event_tickets          (client repo)
~/Event_tickets-server   (server repo)
```

**Output / done looks like:**

```bash
gh repo view istiak133/Event_tickets-server --json visibility --jq .visibility
# PUBLIC
```

### T00.01.02 — First commit on `main` in both repos

**Goal:** Both repos have a `main` branch with one small commit.

**Depends on:** T00.01.01.

**The story:** A pull request needs a target branch. An empty repo has none. This first commit is the **only** commit ever pushed straight to `main`, and it happens before protection exists.

**Technical depth:** The commit holds only two files: a one-line `README.md` and a `.gitignore`. The `.gitignore` in both repos lists at least:

```
node_modules/
.env
.env.*
!.env.example
```

The client repo's `.gitignore` also lists `.next/` and `_Web Instructor Trainee.pdf`. The hiring brief is not ours to publish.

The `!.env.example` line means "track this file even though `.env.*` matches it". That lets us commit the example file with fake values.

**Output / done looks like:**

```bash
git log --oneline main
# a1b2c3d chore: initial commit
git check-ignore .env
# .env
```

### T00.01.03 — Merge settings in both repos

**Goal:** Only merge commits are allowed, and branches are not deleted after merging.

**Depends on:** T00.01.02.

**The story:** We reuse one epic branch for several PRs. If GitHub squashed a PR or deleted the branch after merging, the next PR from that branch would break.

**Technical depth:** The settings are changed with the GitHub CLI:

```bash
gh repo edit istiak133/<repo> \
  --enable-merge-commit \
  --enable-squash-merge=false \
  --enable-rebase-merge=false \
  --delete-branch-on-merge=false
```

What breaks without this: say PR 1 from `epic/E01-auth` is squash-merged. Commits A and B on the branch become one new commit S on `main`. The branch still holds A and B, and Git does not know they equal S. PR 2 then shows A, B and the new commit C, and any line that A or B changed can conflict with S. With a merge commit, A and B themselves are part of `main`, so PR 2 shows only C.

**Output / done looks like:**

```bash
gh api repos/istiak133/<repo> \
  --jq '{merge: .allow_merge_commit, squash: .allow_squash_merge, rebase: .allow_rebase_merge, delete: .delete_branch_on_merge}'
# {"delete":false,"merge":true,"rebase":false,"squash":false}
```

### T00.01.04 — Create the epic branch

**Goal:** `epic/E00-foundation` exists locally and on GitHub in both repos.

**Depends on:** T00.01.02.

**The story:** All E00 work happens on this branch and reaches `main` only through PRs.

**Technical depth:**

```bash
git checkout -b epic/E00-foundation
git push -u origin epic/E00-foundation
```

The `-u` flag links the local branch to the remote one, so later `git push` and `git pull` need no extra arguments.

**Output / done looks like:** `git branch --show-current` prints `epic/E00-foundation`, and the branch appears on GitHub in both repos.

### Acceptance criteria — F00.01

| AC ID | What must be true | How we prove it |
|---|---|---|
| AC00.01.01 | Both repos are public and have `main` as the default branch (R5.3). | `gh repo view <repo> --json visibility,defaultBranchRef`; output saved to `evidence/E00/AC00.01.01/run-01/` with the date. |
| AC00.01.02 | Only merge commits are allowed, and branches are kept after merging, in both repos. | The `gh api` command from T00.01.03 prints `{"delete":false,"merge":true,"rebase":false,"squash":false}`; output saved to `evidence/E00/AC00.01.02/run-01/`. |
| AC00.01.03 | `.env` is ignored, and the hiring PDF is ignored in the client repo. | `git check-ignore .env` prints `.env`, and `git check-ignore "_Web Instructor Trainee.pdf"` prints the file name; saved to `evidence/E00/AC00.01.03/run-01/`. |

**Self-test:** Create a file named `.env` containing `X=1`, run `git status`, and check that `.env` is not listed.

---

## 9. F00.02 — Server skeleton

**Sprint:** S1

**The story:** The server repo is empty. After this feature, `npm run dev` starts an Express server on port 5000. `GET /api/health` answers whether the server and the database are up, and one automated test proves it.

**User story:** "As the developer, I want a minimal server that reports its own health and its database connection, so that I know the whole chain works before adding features."

**Feature goal:** A running Express server with a health route, configuration read from environment variables, a Prisma connection to PostgreSQL, and a passing test.

**Done looks like:** `curl http://localhost:5000/api/health` prints `{"status":"ok","db":"up"}`, and `npm test` passes.

### T00.02.01 — Project setup and folder structure

**Goal:** The server repo has a `package.json`, a fixed Node version and the folder layout below.

**Depends on:** T00.01.04.

**The story:** Before any code, every later file needs a fixed place.

**Technical depth:** `package.json` sets `"type": "module"`, so files use `import` and `export` (ADR-E00-1). `.nvmrc` holds `24`, the Node.js LTS line installed locally (v24.10.0). Render and GitHub Actions read the same file, so all three machines run the same major version. Whether Render reads `.nvmrc` is **to be verified**; if not, set `"engines": { "node": "24.x" }` in `package.json`.

`app.js` builds the Express app but never starts it. `server.js` imports the app and calls `listen`. This split lets tests import the app and send requests to it without opening a real network port.

```
Event_tickets-server/
├── .github/workflows/ci.yml      (T00.04.01)
├── prisma/schema.prisma          (T00.02.04)
├── src/
│   ├── app.js                    builds the Express app; no listen()
│   ├── server.js                 reads config, calls app.listen()
│   ├── config/env.js             reads and checks environment variables
│   ├── lib/prisma.js             one shared Prisma client
│   └── routes/health.routes.js   GET /api/health
├── tests/health.test.js
├── .env.example
├── .gitignore
├── .nvmrc
├── eslint.config.js
└── package.json
```

The scripts in `package.json` are:

| Script | Command | Purpose |
|---|---|---|
| `dev` | `node --watch src/server.js` | Local run; restarts when a file changes |
| `start` | `node src/server.js` | Production run on Render |
| `lint` | `eslint .` | Style and error check |
| `test` | `vitest run` | Runs all tests once |

**Output / done looks like:** `npm install` finishes with no errors, and `npm run lint` exits with code 0.

### T00.02.02 — Express app and the health route

**Goal:** `GET /api/health` returns a JSON status.

**Depends on:** T00.02.01.

**The story:** A health route lets us, Render and the client check whether the server is alive.

**Technical depth:** In this task the route does not check the database yet (that comes in T00.02.04). It always answers `{"status":"ok"}`. The app must also:

1. parse JSON request bodies (`express.json()`), which every later epic needs;
2. return `404` with `{"error":"Not found"}` for any unknown path under `/api`;
3. have one error handler at the end that logs the error and returns `500` with `{"error":"Internal server error"}`, never the stack trace. A stack trace shows file paths and library versions to anyone, which helps an attacker.

API contract:

| Method and path | Success | Failure |
|---|---|---|
| `GET /api/health` | `200 {"status":"ok","db":"up"}` | `503 {"status":"degraded","db":"down"}` when the database query fails (added in T00.02.04) |

**Output / done looks like:**

```bash
curl -i http://localhost:5000/api/health
# HTTP/1.1 200 OK
# {"status":"ok"}
curl -i http://localhost:5000/api/nope
# HTTP/1.1 404 Not Found
# {"error":"Not found"}
```

### T00.02.03 — Configuration from environment variables

**Goal:** All settings come from environment variables, and the server refuses to start if a required one is missing.

**Depends on:** T00.02.02.

**The story:** In E01 we add a JWT secret, and in E04 a Stripe key. If these were written in code, anyone reading the public repo could use them. The brief requires secrets in environment variables (R2.5).

**Technical depth:** `src/config/env.js` loads `.env` in local development (with `dotenv`), reads the variables, checks them, and exports one frozen object. No other file reads `process.env` directly, so every setting has a single source.

| Variable | Required | Example (fake) | Used from |
|---|---|---|---|
| `NODE_ENV` | no, default `development` | `production` | E00 |
| `PORT` | no, default `5000` | `5000` | E00 |
| `DATABASE_URL` | yes | `postgresql://user:pass@host/db?sslmode=require` | E00 |
| `CLIENT_URL` | no in E00, yes from E01 | `https://event-tickets.vercel.app` | E01 |

If `DATABASE_URL` is missing, the process prints `Missing required environment variable: DATABASE_URL` and exits with code 1. A server that starts and then fails on the first request is harder to debug than one that refuses to start.

`.env.example` lists every variable with a fake value and is committed. The real `.env` is never committed (T00.01.02).

**Output / done looks like:**

```bash
DATABASE_URL= npm start
# Missing required environment variable: DATABASE_URL
echo $?
# 1
```

### T00.02.04 — Prisma connection and database health

**Goal:** The health route runs a real query and reports `db: up` or `db: down`.

**Depends on:** T00.02.03, and a PostgreSQL database to connect to. Use a free Neon database for development (the same steps as T00.05.01), or a local PostgreSQL.

**The story:** A server that is up but cannot reach its database is broken for the user. The health route must show that.

**Technical depth:**

- `prisma/schema.prisma` has the `postgresql` datasource and the client generator, but no models yet. The first model (`User`) arrives in E01.
- `src/lib/prisma.js` creates **one** Prisma client and exports it. Every file imports this one. Creating a new client per request would open a new pool of database connections each time, and the Neon free tier has a limited number of connections (the exact limit is **to be verified**).
- The health handler runs `SELECT 1` through Prisma (`prisma.$queryRaw`). If the query succeeds, it returns `200 {"status":"ok","db":"up"}`. If it throws, it logs the error and returns `503 {"status":"degraded","db":"down"}`. 503 means "service unavailable", which tells a host the service is not healthy. 500 would mean a bug in our code.
- The exact Prisma setup (where the URL is configured, the generator name and output folder) changed between Prisma major versions. Follow the official quickstart for the version that `npm install prisma` installs. **To be verified** at install time.

**Output / done looks like:**

```bash
curl http://localhost:5000/api/health
# {"status":"ok","db":"up"}

DATABASE_URL="postgresql://x:y@localhost:1/none" npm start   # in another terminal
curl -i http://localhost:5000/api/health
# HTTP/1.1 503 Service Unavailable
# {"status":"degraded","db":"down"}
```

### T00.02.05 — First automated test

**Goal:** `npm test` runs a test that calls the health route and checks the answer.

**Depends on:** T00.02.04.

**The story:** CI (F00.04) needs something to run. Every later epic adds tests next to this one.

**Technical depth:** `tests/health.test.js` imports the app from `src/app.js`, sends `GET /api/health` with Supertest, and checks two things: the status is `200`, and the body equals `{"status":"ok","db":"up"}`. The test needs a reachable database. Locally that is the development database. In CI it is a PostgreSQL service container (T00.04.01). A second test checks that `GET /api/nope` returns `404`.

**Output / done looks like:**

```bash
npm test
# ✓ tests/health.test.js (2 tests)
# Test Files  1 passed (1)
#      Tests  2 passed (2)
```

### Acceptance criteria — F00.02

| AC ID | What must be true | How we prove it |
|---|---|---|
| AC00.02.01 | With a working database, `GET /api/health` returns `200 {"status":"ok","db":"up"}`. | Test `health returns ok and db up` passes. The `curl -i` output is saved to `evidence/E00/AC00.02.01/run-01/` with the commit ID and date. |
| AC00.02.02 | Without `DATABASE_URL`, the server exits with code 1 and names the missing variable (R2.5, environment part). | The command from T00.02.03 and its output are saved to `evidence/E00/AC00.02.02/run-01/`. |
| AC00.02.03 | With an unreachable database, `GET /api/health` returns `503 {"status":"degraded","db":"down"}`, and no stack trace is sent. | The `curl -i` output from T00.02.04 is saved to `evidence/E00/AC00.02.03/run-01/`. |
| AC00.02.04 | An unknown `/api` path returns `404 {"error":"Not found"}`. | Test `unknown route returns 404` passes. |

**Self-test:** Stop your database (or change one letter in the password in `.env`), restart the server, and call the health route. You should see `db: down` and status 503.

---

## 10. F00.03 — Client skeleton

**Sprint:** S1

**The story:** The client repo holds only docs. After this feature, a Next.js app runs on port 3000. Its home page calls `/api/health` on its own domain, Next.js forwards the call to the server, and the page shows the answer.

**User story:** "As the developer, I want the client to reach the server through its own domain, so that later the login cookie works and private pages survive a reload."

**Feature goal:** A Next.js App Router app with Tailwind CSS, a rewrite that proxies `/api/*` to the server, and a home page that shows the server's health.

**Done looks like:** With both apps running locally, `http://localhost:3000` shows `Server: ok · Database: up`.

### T00.03.01 — Create the Next.js app

**Goal:** A Next.js app (JavaScript, App Router, Tailwind, ESLint, `src/` folder) lives in the client repo root.

**Depends on:** T00.01.04.

**The story:** The repo already contains `docs/`, `README.md` and `.gitignore`. The installer may refuse to run in a folder that already has files.

**Technical depth:** Run `create-next-app` in an empty folder in the scratch area with the options JavaScript, App Router, Tailwind, ESLint, `src/` directory and the `@/*` import alias. Then copy its files into the repo root. Keep our own `README.md`, and merge the two `.gitignore` files. Whether the installer accepts a non-empty folder is **to be verified**. If it does, install directly.

**Output / done looks like:** `npm run dev` serves `http://localhost:3000`, and `npm run build` finishes with no errors.

### T00.03.02 — Rewrite `/api/*` to the server

**Goal:** A request from the browser to `http://localhost:3000/api/health` is answered by the server on port 5000.

**Depends on:** T00.03.01, T00.02.02.

**The story:** ADR-E00-5 proposes that the browser only ever talks to the client's own domain.

**Technical depth:** In `next.config.mjs`, one rewrite maps source `/api/:path*` to destination `${API_URL}/api/:path*`. `API_URL` is a server-side environment variable, with no `NEXT_PUBLIC_` prefix, because the browser never needs it:

| Variable | Local value | Production value |
|---|---|---|
| `API_URL` | `http://localhost:5000` | The Render URL from T00.05.02 |

Rewrites are read when the app is built. So on Vercel, `API_URL` must be set **before** the build. Changing it later needs a redeploy (T00.05.03).

Rejected alternative: calling `https://<server-host>/api/...` directly from the browser. That needs CORS rules on the server. It would also put E01's login cookie on the server's domain, where the client's Next.js middleware cannot read it. Then a private page reloaded on the live site could not tell whether the user is logged in (R5.2).

**Output / done looks like:**

```bash
curl http://localhost:3000/api/health
# {"status":"ok","db":"up"}
```

### T00.03.03 — Home page shows server health

**Goal:** The home page shows `Server: ok · Database: up`, or a clear error.

**Depends on:** T00.03.02.

**The story:** This is the visible proof that browser, client, server and database are connected.

**Technical depth:** The page is a client component, because it fetches from the browser. On load it requests `/api/health` and shows one of three states. Even this tiny page has them, because R5.1 requires loading and error states everywhere:

| State | Text shown |
|---|---|
| Loading | `Checking server…` |
| Success | `Server: ok · Database: up` (or `down`, from the response) |
| Error (network failure or non-JSON answer) | `Server unreachable` |

**Output / done looks like:** With the server running, the page shows the success text. With the server stopped, the page shows `Server unreachable`. In the browser's Network tab, the request goes to `localhost:3000/api/health`, not to port 5000.

### Acceptance criteria — F00.03

| AC ID | What must be true | How we prove it |
|---|---|---|
| AC00.03.01 | The browser reaches the server only through the client's domain. | Screenshot of the Network tab showing `localhost:3000/api/health` with status 200, saved to `evidence/E00/AC00.03.01/run-01/`. |
| AC00.03.02 | The home page shows the loading, success and error states. | Three screenshots (server running, server stopped, during load) saved to `evidence/E00/AC00.03.02/run-01/`. |
| AC00.03.03 | `npm run lint` and `npm run build` succeed. | Command output saved to `evidence/E00/AC00.03.03/run-01/`. |

**Self-test:** Stop the server, reload the page, and check that it shows `Server unreachable` instead of a blank page or a crash.

---

## 11. F00.04 — CI and branch protection

**Sprint:** S1

**The story:** Right now anything can be pushed to `main`, broken or not. After this feature, every PR runs lint, build and tests on GitHub's machines. A PR merges only when they pass, and nobody can push to `main` directly, not even the repo owner.

**User story:** "As the developer, I want every change checked by CI before it reaches `main`, so that `main` always builds and the live site is never broken by an unchecked change."

**Feature goal:** One workflow per repo, and protection rules on `main` that require it.

**Done looks like:** A PR with a failing test cannot be merged, and a direct push to `main` is rejected.

### T00.04.01 — Server CI workflow

**Goal:** `.github/workflows/ci.yml` in the server repo lints and tests every PR into `main` and every push to an `epic/**` branch.

**Depends on:** T00.02.05.

**The story:** The health test needs a real PostgreSQL. CI starts one next to the job.

**Technical depth:** The workflow has one job with the display name `server-ci`. That name becomes the status check name.

| Part | Value |
|---|---|
| Triggers | `pull_request` into `main`; `push` to `epic/**` |
| Runner | `ubuntu-latest` |
| Service container | `postgres:16`, with user `postgres`, password `postgres`, database `event_tickets_test`, port `5432`, and a health check (`pg_isready`) so the steps wait until it accepts connections |
| Environment | `DATABASE_URL=postgresql://postgres:postgres@localhost:5432/event_tickets_test` (a throwaway test database, so this is not a secret) |
| Steps | checkout → set up Node from `.nvmrc` with npm cache → `npm ci` → `npx prisma generate` → `npm run lint` → `npm test` |

`npm ci` installs exactly what `package-lock.json` lists and fails if the lock file is out of date. `npm install` would quietly change versions. From E01 on, a `npx prisma migrate deploy` step runs before the tests to create the tables.

**Output / done looks like:** On the first server PR, the check `server-ci` appears and turns green.

### T00.04.02 — Client CI workflow

**Goal:** `.github/workflows/ci.yml` in the client repo lints and builds every PR into `main`.

**Depends on:** T00.03.03.

**The story:** A Next.js page with a mistake can run in development mode but fail `next build`. Vercel runs `next build`, so CI must too.

**Technical depth:** One job named `client-ci`, with the same triggers and runner as T00.04.01. Steps: checkout → set up Node from `.nvmrc` → `npm ci` → `npm run lint` → `npm run build`. The build needs `API_URL` to be set, because of the rewrite. CI uses `API_URL=http://localhost:5000`, because nothing is called during a build. The client has no tests in E00. Tests are added if a later epic adds client logic worth testing.

**Output / done looks like:** On the first client PR, the check `client-ci` appears and turns green.

### T00.04.03 — Protect `main` in both repos

**Goal:** `main` accepts changes only through a PR whose CI check passed, and the rule applies to administrators too.

**Depends on:** T00.04.01 and T00.04.02 have each run at least once on a PR.

**The story:** GitHub only lists a check as "required" after it has run once. That is why this task comes after the first PRs.

**Technical depth:** The rule, per repo:

| Setting | Value | Why |
|---|---|---|
| Require a pull request before merging | on, with 0 required approvals | We work alone, so nobody else can approve. A required approval would block every PR. |
| Require status checks to pass | on: `server-ci` (server repo) or `client-ci` (client repo) | A red CI blocks the merge. |
| Require branches to be up to date before merging | off | It would force an extra update and CI run before every merge, which costs time we do not have. The merge-commit policy plus `git pull origin main` (index, section 8) keeps branches current. |
| Include administrators (`enforce_admins`) | on | Without it, the owner could still push to `main` directly. |
| Allow force pushes and deletions | off | `main`'s history must never be rewritten. |

These are set in **Settings → Branches** or with `gh api -X PUT repos/istiak133/<repo>/branches/main/protection`. Branch protection on public repos is available on the free plan.

**Output / done looks like:**

```bash
git checkout main && git commit --allow-empty -m "test" && git push origin main
# remote: error: GH006: Protected branch update failed for refs/heads/main.
git reset --hard origin/main   # throw away the test commit
```

### Acceptance criteria — F00.04

| AC ID | What must be true | How we prove it |
|---|---|---|
| AC00.04.01 | A PR with a failing test shows a red check, and GitHub blocks the merge. | On a throwaway branch, change the health test to expect `201` and open a PR. Screenshot of the red check and disabled Merge button saved to `evidence/E00/AC00.04.01/run-01/`. Close the PR afterwards. |
| AC00.04.02 | A direct push to `main` is rejected in both repos, including for the owner. | The terminal output from T00.04.03 for both repos saved to `evidence/E00/AC00.04.02/run-01/`. |
| AC00.04.03 | A green PR merges as a merge commit, and its commits stay in history (R5.3). | `git log --merges --oneline -1` on `main` shows `Merge pull request #<n> from istiak133/epic/E00-foundation`; saved to `evidence/E00/AC00.04.03/run-01/`. |

**Self-test:** Open the Actions tab in each repo and find the last run. Click into it and check that every step, including the tests, ran.

---

## 12. F00.05 — Walking-skeleton deployment

**Sprint:** S1

**The story:** Everything so far runs only on this laptop. After this feature, the database runs on Neon, the server runs on Render, the client runs on Vercel, and the live home page shows the health line.

**User story:** "As the developer, I want both apps live from day one, so that deployment problems show up now and not at the deadline."

**Feature goal:** Live client and server links, both deploying automatically from `main`.

**Done looks like:** The two live checks in section 3 (items 1 and 2) pass.

### T00.05.01 — Production database on Neon

**Goal:** A Neon project with a database named `event_tickets`, and its connection string saved where only the server host can see it.

**Depends on:** F00.02 merged.

**The story:** The live server needs a database that is always on and reachable from the internet.

**Technical depth:** Neon gives two connection strings: a pooled one, which goes through a connection pooler, and a direct one. The server uses the pooled string at run time. Migrations (from E01) may need the direct one. Which string Prisma needs for which job is **to be verified** in E01, when the first migration runs. The connection string goes into Render's environment settings only. It is never committed and never sent to the client.

**Output / done looks like:** In the Neon console, the SQL editor runs `SELECT 1;` and returns `1`.

### T00.05.02 — Deploy the server to Render

**Goal:** The server repo's `main` branch deploys automatically to a Render web service.

**Depends on:** T00.05.01.

**The story:** The client needs a public server address to forward `/api/*` to.

**Technical depth:**

| Render setting | Value |
|---|---|
| Branch | `main` (merged code only; epic branches never deploy) |
| Build command | `npm ci && npx prisma generate` (from E01 on: `&& npx prisma migrate deploy`) |
| Start command | `npm start` |
| Health check path | `/api/health` |
| Environment | `NODE_ENV=production`, `DATABASE_URL=<Neon pooled string>` |

Render sets its own `PORT` variable, and `env.js` reads it, so the app listens where Render expects. The free instance sleeps after a period of no traffic, and the first request then waits while it wakes (**to be verified**: the idle time and wake-up delay). The README (E06) will tell reviewers to expect this.

**Output / done looks like:**

```bash
curl -i https://<server-host>/api/health
# HTTP/2 200
# {"status":"ok","db":"up"}
```

### T00.05.03 — Deploy the client to Vercel

**Goal:** The client repo's `main` branch deploys automatically to Vercel.

**Depends on:** T00.05.02.

**The story:** The rewrite needs the Render URL, which now exists.

**Technical depth:** Import the repo in Vercel, keep the detected Next.js settings, and set `API_URL=https://<server-host>` for the Production environment **before** the first deploy (T00.03.02 explains why). Vercel also builds a preview for each PR. Those previews use the same `API_URL`, so they talk to the production server. That is fine for E00, because the health route has no side effects. Whether previews need a separate server is reconsidered in E04, when payments are involved.

**Output / done looks like:** `https://<client-host>/` shows `Server: ok · Database: up`.

### T00.05.04 — Record the live links

**Goal:** Both live links are written in both repos' README files and in the epic index.

**Depends on:** T00.05.03.

**The story:** Reviewers, the submission form and E06 all need these links.

**Technical depth:** Add one "Live" line to each README with the client link and the server health link. This is a small PR on the epic branch in each repo.

**Output / done looks like:** Both READMEs on GitHub show the two links, and both links open.

### Acceptance criteria — F00.05

| AC ID | What must be true | How we prove it |
|---|---|---|
| AC00.05.01 | The live server health route returns `200 {"status":"ok","db":"up"}` (R5.2, skeleton). | `curl -i` output with the date saved to `evidence/E00/AC00.05.01/run-01/`. |
| AC00.05.02 | The live client home page shows `Server: ok · Database: up`, and the request goes to the client's own domain. | Screenshot of the page and its Network tab saved to `evidence/E00/AC00.05.02/run-01/`. |
| AC00.05.03 | No secret is in either repo's history. | `git log -p --all \| grep -n "postgresql://"` shows only the fake value from `.env.example` and the CI test URL; output saved to `evidence/E00/AC00.05.03/run-01/`. |

**Self-test:** Open the live client link in a private browser window on your phone, and check that the health line appears.

---

## 13. Epic exit checklist

- [ ] All ACs from AC00.01.01 to AC00.05.03 pass, with evidence saved
- [ ] ADR-E00-1 to ADR-E00-8 written in `docs/adr/`
- [ ] CI green on `main` in both repos
- [ ] Both READMEs show the live links
- [ ] Placeholders in section 5 are still accurate
- [ ] Demo works: open the live client link and see `Server: ok · Database: up`
- [ ] `epic/E00-foundation` deleted in both repos, after its last PR merges

---

## 14. What the next epic picks up

After E00, the system runs end to end, but it knows nothing about people. Nusrat cannot sign up, so she cannot publish "Dhaka Tech Fest 2026". Tanvir cannot log in, and no page or API is private.

**E01 — [E01-auth-and-jwt.md](E01-auth-and-jwt.md)** fixes this. It adds:

- the first table, `users`, and the first migration;
- registration and login with email and password, plus Google login;
- a server-issued JWT, and the `verifyToken` and role-checking middleware;
- private pages that redirect to login and back.

What E01 reuses from E00:

- `env.js`, for the new `JWT_SECRET` and `GOOGLE_CLIENT_ID` variables;
- the shared Prisma client;
- the error handler;
- the `/api/*` rewrite, through which the login cookie will travel (ADR-E00-5 is confirmed there);
- both CI workflows, which gain the migration step;
- the protected `main` branches and the branch and PR rules.
