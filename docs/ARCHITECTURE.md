# Architecture

ChatVibe Analyzer is a static, single-page web application.

## Components

- `index.html` contains the interface, parsers, analysis logic, report rendering, games, and share-card generation.
- `privacy.html` explains the privacy model for users.
- `manifest.json` provides web app metadata and icons.
- `404.html` handles unknown GitHub Pages routes.
- `examples/` contains synthetic data for safe testing.
- `docs/` contains maintainer and contributor documentation.

## Supported inputs

- WhatsApp text exports
- WhatsApp zip exports containing a text chat
- Telegram Desktop JSON exports
- Pasted chat text
- Built-in demo data

## Design constraints

- No analysis backend
- No account system
- No tracking
- No advertising
- Mobile-first interface
- Share output limited to scores and counts by default

## Future refactoring

The current single-file design makes deployment simple and auditable. If the application grows, parser and analysis modules can be separated while preserving the local-only data flow.
