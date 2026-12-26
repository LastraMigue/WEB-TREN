# WEB-TREN

A website built on **Liferay DXP** that improves the current Renfe website. It is a project requested by **Minsait**.

Our goal is simple: a traveler can **check if a train is late**, **find a train, choose a seat and buy a ticket** (with a simulated payment), and **find help** without getting lost in many pages. Everything must be easy to read, easy to use and accessible.

## What the website has

| Page | What it does |
| :--- | :--- |
| Home | Quick train search, quick delay check, service alerts, popular routes |
| Book a train (5 steps) | Search and results, fare and passengers, seat selection, payment, confirmation with e-ticket |
| Train status | Long and medium distance: type your train number and see the delay and where it is. Cercanías: choose a station or line and see the next trains with their delay |
| Sign in | Sign in, create an account, forgot password |
| My trips | Your tickets, upcoming and past, and cancellation |
| Help and information | FAQ by topic with search, travel information, contact form |
| Legal | Privacy, cookies, terms and accessibility statement |

Few pages, no sub-menus. Every page must follow **WCAG 2.2 AA**.

## How it works

- **Liferay DXP 2026.q3** (workspace in this repository): site, pages, fragments, Liferay Objects (`Booking`, `Passenger`, `SeatReservation`, `ContactMessage`), users and permissions.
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

## Plan

Deadline: **Thursday 14 January 2027**. We plan to finish on **13 January** and keep the 14th as a safety day.

| Sprint | Dates | Goal |
| :--- | :--- | :--- |
| Sprint 1 | 28 Dec 2026 – 2 Jan 2027 | Foundations, design system, live train status by number, data model, home page |
| Sprint 2 | 3 Jan – 9 Jan 2027 | Cercanías status, booking, seats, sign in, payment, tickets, help and legal pages |
| Sprint 3 | 10 Jan – 13 Jan 2027 | Accessibility audit, end-to-end tests, documentation, demo and release `v1.0.0` |

Feature freeze: **Sunday 10 January, 20:00**. After that we only fix bugs.

Some days are holidays in Spain (31 Dec, 1 Jan, 6 Jan). If we are late, we cut in this order: English UI (not planned), seat-hold timer, calendar file, contact form, QR code in the ticket.

## How we work

The backlog has three levels, linked as sub-issues:

1. **Epic** `[EPIC-n]`: a big goal. One branch per epic.
2. **User Story** `[US-nn]`: something a traveler can do. It has 4 tasks, one for each member.
3. **Task** `[T-nn.m]`: a small piece of work, explained step by step.

Labels: `epic`, `user-story`, `task`, `area:*` (what kind of work), `sprint1` / `sprint2` / `sprint3`, `owner:*` (who does it).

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
