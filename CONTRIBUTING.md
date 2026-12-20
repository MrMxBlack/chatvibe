# Contributing to ChatVibe Analyzer

Thank you for helping improve ChatVibe Analyzer.

## Privacy rule

Never upload or attach a real private chat export to an issue, pull request, screenshot, or test file.

Use one of these instead:

- The built-in demo
- A small synthetic chat with invented names and messages
- A redacted excerpt that contains no personal information

## Ways to contribute

- Report a bug with a synthetic reproduction case
- Improve translations
- Improve accessibility
- Fix documentation
- Add tests for WhatsApp and Telegram export formats
- Suggest a privacy-safe feature

## Development

ChatVibe is a static site with the main application in `index.html`.

Run it locally with:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

Before submitting a change:

1. Test with the built-in demo.
2. Test with a synthetic WhatsApp export.
3. Test with a synthetic Telegram JSON export when relevant.
4. Check the layout on a narrow mobile screen.
5. Confirm that chat contents are not sent to a server.
6. Confirm that share cards do not expose message text by default.

## Pull requests

Keep each pull request focused on one change. Explain:

- What changed
- Why it changed
- How you tested it
- Whether privacy behavior changed

## Translations

When adding or improving a language, keep labels short enough for mobile screens and avoid changing score meanings between languages.
