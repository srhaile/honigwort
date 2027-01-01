# HonigWort — German A1–A2 Vocabulary PWA

A zero-dependency Progressive Web App for learning Goethe A1–A2 German vocabulary with SM-2 spaced repetition, Web Speech API pronunciation, custom CSV import, and full offline support.

## Features

- **Curated Goethe A1–A2 Bank**: 280 words across 13 topics ("Hives") with gender articles (`der`/`die`/`das`), plurals, and example sentences.
- **SM-2 Spaced Repetition**: Auto-graded scheduling persisted locally in `localStorage`. Missed words return after 3 cards in the same session until answered correctly, then schedule across days (`1d → 6d → longer`, shortened per lapse).
- **Type-to-Answer Practice**: `DE → EN`, `EN → DE`, or `Mixed` direction with umlaut/ß helper buttons, smart answer matching, and a **Don't know — Show Answer** reveal button.
- **German Pronunciation**: Built-in `de-DE` speech synthesis with adjustable speed (`0.75x`, `1.0x`, `1.25x`) and optional auto-play.
- **Word Explorer & Progress Dashboard**: Filterable word table, daily streak & nectar goal tracker, and honeycomb mastery grid.
- **Custom Import & JSON Backup**: Import your own Goethe CSV/TSV word lists and export/import full progress backups.
- **Installable Offline PWA**: Pre-cached via Service Worker (`sw.js`) with Web App Manifest (`manifest.json`) and custom icons.

## Live App & Installation

Open **[https://srhaile.github.io/honigwort/](https://srhaile.github.io/honigwort/)** in your browser:
- **Android / Chrome / Edge**: Tap **Install HonigWort App** in the sidebar or use your browser's **Install app** prompt.
- **iOS / Safari**: Tap **Share → Add to Home Screen**.

## Local Development

Serve the directory over HTTP (required for Service Worker registration):

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.
