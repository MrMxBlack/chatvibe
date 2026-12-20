# ChatVibe Analyzer

<p align="center">
  <img src="og-image.png" alt="ChatVibe Analyzer" width="720">
</p>

<p align="center">
  <strong>Turn a WhatsApp or Telegram chat export into a private, fun relationship report.</strong>
</p>

<p align="center">
  <a href="https://mrmxblack.github.io/chatvibe/"><strong>Open the live app</strong></a>
  ·
  <a href="https://mrmxblack.github.io/chatvibe/privacy.html">Privacy</a>
  ·
  <a href="CONTRIBUTING.md">Contributing</a>
  ·
  <a href="LICENSE">MIT License</a>
</p>

## Why ChatVibe?

Most chat analyzers ask you to upload deeply personal conversations to a server. ChatVibe takes the opposite approach: the analysis runs locally in your browser, so your chat file stays on your device.

- No account
- No chat upload
- No tracking
- No ads
- Works as a single self-contained web page

You can verify the privacy model yourself: load the page, switch on airplane mode, and analyze a chat. It still works.

## Features

- Green Flag Score and Chat Chemistry
- Who texts more, who replies faster, and who starts the conversation
- Fun awards for every participant
- Love, sorry, thanks, and laughter meters
- Chat Wrapped slideshow
- Versus Battle card
- Guess Who Said It game
- Side-by-side comparison of two chats
- Funniest Moments
- Screenshot Story Studio
- Story-ready share cards with scores and counts only, never message text
- Six languages: English, Bangla, Hindi, Spanish, Portuguese, and Bahasa Indonesia

## How to use

1. Export a WhatsApp chat without media as `.txt` or `.zip`, or export a Telegram chat from Telegram Desktop as JSON.
2. Open the [live app](https://mrmxblack.github.io/chatvibe/).
3. Drop the file, paste chat text, or try the built-in demo.
4. Explore the report, play the game, and download share cards.

## Privacy model

Everything is calculated locally in the browser with JavaScript. Chat data is not sent to a ChatVibe server because there is no ChatVibe backend for analysis.

The page may load fonts and the JSZip library to open `.zip` exports. Those requests do not include your chat contents.

Share cards are designed to contain scores and counts only. Always review a card before sharing it publicly.

## Run locally

ChatVibe is a static site. Clone the repository and open `index.html`, or serve the folder with any static file server:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Project structure

```text
index.html       Main application
privacy.html     Privacy page
404.html         Not-found page
manifest.json    Web app manifest
favicon.svg      Browser icon
icon-192.png     App icon
icon-512.png     App icon
og-image.png     Social preview image
robots.txt       Search crawler rules
sitemap.xml      Search sitemap
```

## Roadmap

- Improve accessibility and keyboard navigation
- Expand language support
- Add more export-format edge-case tests
- Improve documentation and contributor guides
- Add privacy-safe example reports

## Contributing

Bug reports, translation improvements, accessibility fixes, and documentation contributions are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

Never attach a real private chat export to an issue or pull request. Use the built-in demo or a small synthetic example with invented names and messages.

## Security

Please read [SECURITY.md](SECURITY.md) before reporting a security or privacy issue.

## License

ChatVibe Analyzer is released under the [MIT License](LICENSE).
