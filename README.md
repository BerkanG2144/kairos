# Kairos

A study tracker and semester planner that runs entirely in the browser. It works offline, needs no account and keeps all data on your device.

**[Open the live app](https://berkang2144.github.io/kairos/)** · the interface is in German and built for desktop

![Home page with today's tasks, the running timer and the day's timeline](docs/images/home.png)

I am a Computational and Data Science student at KIT and use Kairos to plan my own semester. It began as a single HTML file, which is still in [`legacy/`](legacy/lernzeit-legacy.html), and was rebuilt as a typed and tested web app that can still import the old backups.

## Features

- **Timer** per subject or task, with pauses. It survives reloads, and if the page was closed or the computer slept, you can stop it retroactively.
- **Weekly plan** with drag and drop. Unfinished tasks move to the next day.
- **Calendar** in week and month view, with recurring blocks and deadlines. Tracked time appears next to planned time.
- **Statistics** by day, week, month and year, broken down by subject.
- **Exam pages** with a countdown and a small rich-text editor for notes.
- **Backups** as a JSON file, or automatically to a local folder in Chrome and Edge.

| Weekly plan | Calendar |
| --- | --- |
| ![Weekly plan with tasks per day](docs/images/plan.png) | ![Week view with planned and tracked blocks](docs/images/calendar.png) |

![Statistics for the current week by subject](docs/images/statistics.png)

_The screenshots show generated sample data._

## Tech stack

React 19, TypeScript (strict), Vite, CSS Modules, IndexedDB, Vitest, Playwright and GitHub Actions. React and two bundled fonts are the only runtime dependencies.

## How it is built

```text
src/
├── domain/     pure functions: sessions, statistics, tasks, migrations
├── state/      store, day rollover, gap detection, folder backup
├── storage/    storage interface with IndexedDB and in-memory versions
├── features/   one folder per page or feature
└── components/ shared UI
e2e/            Playwright tests
```

- **Logic is separate from the UI.** Rules such as splitting a session at midnight are pure functions, so they can be tested without a browser.
- **Old data stays readable.** The data model is versioned, and older backups are migrated on import. One end-to-end test compares the results with the original HTML file.
- **Storage sits behind an interface**, so a sync backend could be added later without changing the UI.
- **Imported notes are sanitized** before they are displayed.

## Run it locally

Requires Node.js 20.19 or newer.

```bash
git clone https://github.com/BerkanG2144/kairos.git
cd kairos
npm ci
npm run dev
```

## Tests

```bash
npm test                         # unit tests
npx playwright install chromium  # once
npm run e2e                      # end-to-end tests
```

Every push to `main` runs both test suites and the build. The app is deployed to GitHub Pages only if they pass.

## Known limitations

- There is no sync between devices.
- Phones are not supported.
- Automatic folder backups need Chrome or Edge on desktop.
