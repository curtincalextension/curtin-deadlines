# Curtin Deadlines

A Chrome extension that keeps all your Curtin assessment deadlines in one place.

Drop in a unit outline PDF, fetch deadlines by unit code, or add them by hand. Everything is stored locally in Chrome; the only network calls go to the public Curtin unit outline API (`curtin.outsystems.app`).

> This is an independent, unofficial project. It is not affiliated with, endorsed by, or sponsored by Curtin University.

[Landing page](https://curtincalextension.github.io/curtin-deadlines/) · [Report an issue](https://github.com/curtincalextension/curtin-deadlines/issues)

## Features

- **PDF import**: extracts deadlines from the assessment schedule and program calendar of a standard Curtin unit outline
- **API fetch**: enter a unit code and semester to pull titles, weights and due dates (no login needed)
- **Manual add**: by week number or exact date, with a live date preview
- **Timetable import**: drop in your `.ics` timetable to resolve TBA deadlines against your classes
- **Recurring assessments** expand into numbered cards and collapse to the next upcoming one
- **Urgency colours**, **`.ics` export** with reminders, JSON backup/restore, dark mode

## Install

Download the latest build from [Releases](https://github.com/curtincalextension/curtin-deadlines/releases), or build from source:

```bash
git clone https://github.com/curtincalextension/curtin-deadlines.git
cd curtin-deadlines
npm install
npm run build   # output in build/
```

Then open `chrome://extensions`, enable **Developer mode**, click **Load unpacked** and select `build/`.

| Command | Purpose |
|---|---|
| `npm run watch` | Rebuild on change |
| `npm test` | Run tests (Vitest) |
| `npm run lint` | ESLint |
| `npm run format` | Prettier |

## How it works

**PDF**: the parser reads the *Assessment Schedule* and *Program Calendar* tables of the OASIS unit outline template. Image-scanned PDFs and non-standard layouts aren't supported; use the API fetch for those (e.g. ELEN1000).

**API**: the unit code is resolved to a unit version from a cached unit list, then the outline for the chosen semester is fetched. Titles and weights come from `AS_TASK`, due dates from `PC_TEXT`.

Source is in `src/`: `pdf/`, `ics/`, `domain/`, `api/`, `storage/` and `ui/`, with `sidePanel.ts` as the entry point.

## Contributing

Issues and PRs are welcome, especially unit outlines that don't parse (include the unit code and semester). Please open an issue before large changes.

## License

[MIT](LICENSE)
