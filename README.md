# WEB-TREN

A website built on **Liferay DXP** that improves the current Renfe website. It is a project requested by **Minsait**.

Our goal is simple: a traveler can **check if a train is late**, **find a train, choose a seat and buy a ticket** (with a simulated payment), and **find help** without getting lost in many pages. Everything must be easy to read, easy to use and accessible.

## What the website has

| Page | What it does |
| :--- | :--- |
| Home | Quick train search, quick delay check, popular routes, how it works |
| Book a train (6 steps) | Search, results, fare and passengers, seat selection, payment, confirmation with e-ticket |
| Train status | Long and medium distance: type your train number and see the delay and where it is. Cercanías: choose a station or line and see the next trains with their delay |
| Sign in | Sign in, create an account, forgot password |
| My trips | Your tickets, upcoming and past |
| Help and information | FAQ by topic (at least 12 questions) and travel information blocks |
| Legal | Privacy, cookies, terms and accessibility statement |

Few pages, no sub-menus. Every page must follow **WCAG 2.2 AA**.

## How it works

- **Liferay DXP 2026.q3** (workspace in this repository): site, pages, fragments, Liferay Objects (`Booking`, `Passenger`, `SeatReservation`), users and permissions.
- **Renfe data service** (Node.js, folder `services/renfe-data`, port 3001): reads the public Renfe data, calculates delays and answers the web with JSON and CORS. It also simulates the payment gateway.
- **Data attribution:** every page that shows Renfe data must show *"Origen de los datos: Renfe Operadora"*.

### Decisions already taken

- Long and medium distance trains have a specific train, so we can check them by **train number** and we can **book a seat**.
- Cercanías tickets are for a trip, not for a specific train. So Cercanías is **check only** (by station or line), no booking.
- Renfe has **no public API to sell tickets**. Fares, seats and payment are a **simulation in demo mode**. Nobody types a real card, ever. Use the test cards from the payment story.
- The website language is **Spanish**. The issues and the technical docs are in English.
- To buy a ticket you must be signed in (so "My trips" works).

## Team

| Member | Proposed role | GitHub |
| :--- | :--- | :--- |
| Miguel Ángel Lastra (Migue) | Lead developer, version control, Scrum Master, release manager | `LastraMigue` |
| Miguel | UX/UI designer and front-end developer | to be added |
| Baku | Core developer | to be added |
| Juanma | Core developer | to be added |

Each issue has an `owner:` label with the name of the person who does it. When the GitHub users are added, the issues are assigned to them.

## Plan (14 days)

The project must be finished in less than 15 days. We work from **Monday 28 December 2026 to Sunday 10 January 2027**. The days **11 to 14 January** are only safety days: no new features, only bug fixes and checks. The hard deadline is **Thursday 14 January 2027**.

| Sprint | Dates | Goal |
| :--- | :--- | :--- |
| Sprint 1 | 28 Dec to 1 Jan | Repository and Liferay workspace, design system, data service, live train status by number, data model, sign in |
| Sprint 2 | 2 Jan to 6 Jan | Cercanías status, Home, search, fares and passengers, seats, payment, help page |
| Sprint 3 | 7 Jan to 10 Jan | Confirmation and My trips, accessibility audit, tests, documentation, demo and release `v1.0.0` |

**Feature freeze: Friday 8 January, 20:00.** After that we only fix bugs. The delivery must be ready on **10 January**.

Spanish holidays inside the plan: 1 January and 6 January.

### What was cut to fit in 14 days

The tasks below are closed as *not planned* and have the label `out-of-scope`. They can be reopened if the team has time left.

- Audit of the Renfe website (T-02.3) and the stations with the same name (T-06.3)
- Stops timeline of a train (T-05.2), filters and sorting of the results (T-08.3)
- Separate seat messages task (T-11.4) and custom styling of the sign-in forms (T-12.2)
- QR code, print styles and calendar file of the e-ticket (T-14.3, T-14.4)
- Cancellation and trip detail in My trips (T-15.2, T-15.3)
- Service alerts, SEO and Lighthouse on the Home page (T-16.3, T-16.4)
- FAQ search (T-17.3)
- Contact form, cookie banner, 404 and error pages (T-18.1, T-18.3, T-18.4)
- NVDA walkthrough and visual accessibility checks (T-19.3, T-19.4)
- Full data model diagram document (T-07.4)

If we are late, we cut more in this order (proposal, the team confirms it in the first week): 1) the "Which ticket helper" on the Help page, 2) the "Assign for me" seat helper, 3) the line filter in Cercanías (keep the station search), 4) the "How it works" and popular routes sections of the Home page, 5) the screenshots of the user guide.

## How we work

The backlog has three levels, linked as sub-issues:

1. **Epic** `[EPIC-n]`: a big goal. One branch per epic.
2. **User Story** `[US-nn]`: something a traveler can do. Most stories have one task for each member.
3. **Task** `[T-nn.m]`: a small piece of work, explained step by step.

There are 7 epics, 21 user stories and 64 tasks in the plan (about 16 per person).

Labels: `epic`, `user-story`, `task`, `area:*` (what kind of work), `sprint1` / `sprint2` / `sprint3`, `owner:*` (who does it), `out-of-scope` (cut from the 14-day plan).

Git rules:

- `main` has only finished releases. `develop` is where we join the work. Nobody commits directly to them.
- One branch per epic: `feature/epic-1-foundations`, `feature/epic-2-train-status`, and so on. The whole team commits to the epic branch.
- Commit messages: `feat: add the status badge (#42)`. Use `feat`, `fix`, `docs`, `style`, `refactor`, `test` or `chore`, and the issue number.
- Everything reaches `develop` through a Pull Request approved by a teammate.
- Pull before you start. Push small commits often.

## Getting started

1. Install Git, JDK 21, Blade CLI and Node.js 18 or newer (the same tools as in the Liferay course).
2. Clone the repository:
   ```
   git clone https://github.com/LastraMigue/WEB-TREN.git
   cd WEB-TREN
   git checkout develop
   ```
3. The Liferay workspace and the setup guide are added in issue **T-01.2**. After that, this README will have the exact commands to start Liferay.

## Rules that protect us

- **Never commit** a Liferay activation key, a password, a token or a client secret. The `.gitignore` already blocks the usual places.
- **Never type a real card number.** The payment is a demo.
- Do not copy text from the Renfe website. Read it, understand it and write it again in your own words, and keep the link to the source.

## Repository layout (target)

```
WEB-TREN/
  README.md
  docs/                  plans, wireframes, architecture, user guide, reports
  services/renfe-data/   Node service: Renfe data and payment simulator (port 3001)
  client-extensions/     theme CSS and global JS for Liferay
  liferay-exports/       fragments, objects, pages and content exported from Liferay
  configs/ modules/ themes/ gradle...   Liferay workspace
```

## Questions for Minsait

- Can we use the unofficial JSON file that the public Renfe train viewer loads for long distance trains?
- Which license key do we use for the real project (Free Tier or a developer key)?
- Is a simulated payment enough, since Renfe has no public sales API?
