# claude-skills

Personal [Agent Skills](https://docs.claude.com/en/docs/agents-and-tools/agent-skills) for Claude Code.

## Skills

| Skill | Description |
|-------|-------------|
| [anki-cards](anki-cards/) | Turn things learned in the current session into Anki cloze cards and push them via AnkiConnect |

Each skill's directory has its own README with setup and usage.

## Install

Clone, then symlink the skills you want into `~/.claude/skills/`:

```bash
git clone https://github.com/<you>/claude-skills.git
ln -s "$(pwd)/claude-skills/anki-cards" ~/.claude/skills/anki-cards
```

Check each skill's README for prerequisites.

## Layout

One directory per skill:

```
<skill-name>/
├── SKILL.md      # instructions for Claude (frontmatter name/description = trigger)
├── README.md     # setup & usage for humans
├── scripts/      # executable helpers (only if needed)
└── references/   # longer docs loaded on demand (only if needed)
```

## License

MIT
