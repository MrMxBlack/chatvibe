<p align="center">
  <img src="icon-192.png" alt="ChatVibe Analyzer icon" width="112">
</p>

<h1 align="center">ChatVibe Analyzer</h1>

<p align="center">
  <strong>Private WhatsApp and Telegram chat analysis, entirely in your browser.</strong>
</p>

<p align="center">
  Turn a chat export into a fun relationship report without uploading the conversation.
</p>

<p align="center">
  <a href="https://mrmxblack.github.io/chatvibe/"><img alt="Live app" src="https://img.shields.io/badge/Live_App-Open_ChatVibe-22c55e?style=for-the-badge"></a>
  <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/License-MIT-blue?style=for-the-badge"></a>
  <a href="CONTRIBUTING.md"><img alt="Contributions welcome" src="https://img.shields.io/badge/Contributions-Welcome-purple?style=for-the-badge"></a>
</p>

<p align="center">
  <img src="og-image.png" alt="ChatVibe Analyzer preview" width="860">
</p>

## The idea

Your chats contain some of the most personal data on your phone. ChatVibe was built around one rule:

> **The conversation should never need to leave the device.**

There is no analysis backend, no account, no tracking, and no ads. Import a WhatsApp or Telegram export, explore the report, and share only the scores and counts you choose.

## Try it in one minute

1. Open the [live app](https://mrmxblack.github.io/chatvibe/).
2. Try the built-in demo, or export a chat:
   - WhatsApp: export without media as `.txt` or `.zip`
   - Telegram Desktop: export as JSON
3. Drop the file into ChatVibe.
4. Explore the report, games, and share cards.

Want proof of the privacy model? Load the page, turn on airplane mode, and analyze a chat. It still works.

## What you get

| Report | What it shows |
| --- | --- |
| Green Flag Score | A playful overall signal from conversation patterns |
| Chat Chemistry | Balance, responsiveness, and interaction style |
| Conversation balance | Who texts more, replies faster, and starts chats |
| Fun awards | Light-hearted titles for every participant |
| Emotion meters | Love, sorry, thanks, and laughter signals |
| Chat Wrapped | A slideshow-style summary of the conversation |
| Versus Battle | A head-to-head comparison card |
| Guess Who Said It | A game built from the chat |
| Compare chats | Two conversations side by side |
| Funniest Moments | Highlights worth revisiting |
| Screenshot Story Studio | Story-ready cards with scores and counts only |

## Privacy by design

| Question | ChatVibe answer |
| --- | --- |
| Is the chat uploaded? | No |
| Is an account required? | No |
| Is there tracking? | No |
| Are there ads? | No |
| Do share cards include message text? | No, they use scores and counts |
| Can it work offline after loading? | Yes |

The page may load fonts and the JSZip library used to open `.zip` exports. Those requests do not include chat contents.

Read the full [privacy model](docs/PRIVACY_MODEL.md) and [privacy page](https://mrmxblack.github.io/chatvibe/privacy.html).

## How it works

```mermaid
flowchart LR
    A[WhatsApp or Telegram export] --> B[Browser file reader]
    B --> C[Local parser]
    C --> D[Local analysis]
    D --> E[Report and games]
    D --> F[Score-only share cards]
```

Everything after the page loads happens on the user's device. See [Architecture](docs/ARCHITECTURE.md) for the project layout and data flow.

## Languages

ChatVibe currently supports:

- English
- Bangla
- Hindi
- Spanish
- Portuguese
- Bahasa Indonesia

Translation improvements are welcome. See [Contributing](CONTRIBUTING.md).

## Run locally

ChatVibe is a static site. Clone the repository and serve the folder:

```bash
git clone https://github.com/MrMxBlack/chatvibe.git
cd chatvibe
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

You can also open `index.html` directly in a browser.

## Synthetic example

The repository includes a small invented chat for safe testing:

- [examples/synthetic-whatsapp-chat.txt](examples/synthetic-whatsapp-chat.txt)

Never use a real private chat in an issue, pull request, screenshot, or test file.

## Project structure

```text
index.html          Main application
privacy.html        Privacy page
404.html            Not-found page
manifest.json       Web app manifest
docs/               Architecture and privacy documentation
examples/           Synthetic test data
.github/            Issue and pull request templates
```

## Roadmap

- [ ] Accessibility and keyboard navigation improvements
- [ ] More export-format edge-case tests
- [ ] Additional languages
- [ ] Privacy-safe example reports
- [ ] Better contributor documentation
- [ ] Performance improvements for very large exports

## Maintainer note

ChatVibe is maintained by an independent creator in Bangladesh, working entirely from a phone. The goal is simple: make useful chat insights available to everyone without asking people to hand over private conversations.

If ChatVibe helps you, starring the repository helps other people discover a privacy-first alternative.

## Contributing

Bug reports, translations, accessibility fixes, documentation, and synthetic test cases are welcome.

Please read:

- [Contributing guide](CONTRIBUTING.md)
- [Code of Conduct](CODE_OF_CONDUCT.md)
- [Security policy](SECURITY.md)
- [Support guide](SUPPORT.md)

## License

Released under the [MIT License](LICENSE).
