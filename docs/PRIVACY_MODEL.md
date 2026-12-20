# Privacy Model

ChatVibe Analyzer is designed so private conversations stay on the user's device.

## Data flow

1. The user selects a WhatsApp or Telegram export, pastes text, or opens the demo.
2. The browser reads the selected content locally.
3. JavaScript parses and analyzes the conversation in the page.
4. The report, games, and share cards are generated locally.
5. The user chooses whether to download or share a score-only card.

There is no ChatVibe analysis backend receiving the chat.

## Network requests

The page may load fonts and the JSZip library. Those requests are for static assets and do not include chat contents.

After the page and its assets have loaded, analysis can continue with the network disabled.

## Sharing

Share cards are designed around scores and counts. They should not include message text by default. Users should still review every card before sharing.

## Contributor rule

Real private chats must never be used in issues, pull requests, screenshots, fixtures, or tests. Use synthetic data with invented names and messages.
