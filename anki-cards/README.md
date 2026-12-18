# anki-cards

Turn things learned in the current Claude Code session into Anki cloze cards and push them via [AnkiConnect](https://ankiweb.net/shared/info/2055492159).

## Setup

1. Install [Anki desktop](https://apps.ankiweb.net/):

   ```bash
   brew install --cask anki   # macOS
   ```

2. Install the AnkiConnect add-on:
   - Open Anki → **Tools → Add-ons → Get Add-ons**
   - Enter code `2055492159`, then restart Anki

3. Verify (Anki must be running — AnkiConnect only works while it is open):

   ```bash
   curl -s localhost:8765 -X POST -d '{"action":"version","version":6}'
   # → {"result": 6, "error": null}
   ```

## Usage

With Anki running, just ask Claude Code in any session:

> 오늘 배운 것 카드화해줘 / make anki cards from this session

Claude extracts the learning points, shows you draft cloze cards for review, then pushes the approved ones to the `Dev` deck (created automatically; say e.g. "English 덱에 넣어줘" to target another deck). Duplicates are rejected by Anki and reported back.

## Card rules

- One card = one fact, cloze (`{{c1::answer}}`) format
- Only things actually learned the hard way — no generic trivia
- Tagged `claude` + a topic tag (`git`, `network`, ...)
