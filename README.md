<img src="assets/logo.svg" alt="lean-engineer logo: two blocks plugged together to form an L" width="128">

# lean-engineer

**An extension to an extension.** A Claude Code skill that works alongside [Ponytail](https://github.com/DietrichGebert/ponytail).

- **Ponytail** decides what to build and keeps the change small.
- **lean-engineer** decides how to search, run tools and manage context, so there are fewer turns and less to re-read. Where they overlap, Ponytail wins.

Unofficial: not made or endorsed by Ponytail's author. It contains none of Ponytail's code and also works without it.

## Install

In Claude Code:

```
/plugin marketplace add gab496218-ui/lean-engineer
/plugin install lean-engineer@lean-engineer
```

Or copy `skills/lean-engineer` into `~/.claude/skills/`. Claude picks it for multi-step tasks.

## Optional: compact earlier

Every turn re-sends the conversation, so long chats cost the most. To compact around 200k tokens, add this to `~/.claude/settings.json`:

```json
"autoCompactWindow": 200000
```

Compaction summarizes older messages, so small details can be lost. The skill does not change this setting for you.

## Status

The skill's own savings have not been benchmarked. It is instructions only: no hooks, no scripts, no network calls.

## Credits

Made by [gab496218-ui](https://github.com/gab496218-ui) with Claude, which wrote the skill and drew the logo.
