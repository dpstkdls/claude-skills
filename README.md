# claude-skills

Personal [Agent Skills](https://docs.claude.com/en/docs/agents-and-tools/agent-skills) for Claude Code.

## Skills

| Skill | Description | Example triggers |
|-------|-------------|------------------|
| [anki-cards](anki-cards/) | Turn things learned in the current session into Anki cloze cards and push them via AnkiConnect | "오늘 배운 것 카드화해줘", "이거 anki에 넣어줘", "make anki cards" |

## Install

Symlink the skill you want into `~/.claude/skills/`:

```bash
git clone https://github.com/<you>/claude-skills.git
ln -s "$(pwd)/claude-skills/anki-cards" ~/.claude/skills/anki-cards
```

## Setup: anki-cards

1. Install [Anki desktop](https://apps.ankiweb.net/):

   ```bash
   brew install --cask anki   # macOS
   ```

2. Install the [AnkiConnect](https://ankiweb.net/shared/info/2055492159) add-on:
   - Open Anki → **Tools → Add-ons → Get Add-ons**
   - Enter code `2055492159`, then restart Anki

3. Verify (Anki must be running — AnkiConnect only works while it is open):

   ```bash
   curl -s localhost:8765 -X POST -d '{"action":"version","version":6}'
   # → {"result": 6, "error": null}
   ```

### Usage

With Anki running, just ask Claude Code in any session:

> 오늘 배운 것 카드화해줘 / make anki cards from this session

Claude extracts the learning points, shows you draft cloze cards for review, then pushes the approved ones to the `Dev` deck (created automatically; say e.g. "English 덱에 넣어줘" to target another deck). Duplicates are rejected by Anki and reported back.

## Layout

One directory per skill, each with a `SKILL.md` (frontmatter `name` + `description` for triggering, body for instructions). Longer references go in `references/`, executable helpers in `scripts/` — only when a skill actually needs them.

## License

MIT
