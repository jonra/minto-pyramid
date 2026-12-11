# minto-pyramid

A Claude skill that makes Claude write and review business writing with the **Minto Pyramid Principle**: the answer comes first, two to five grouped points support it, and evidence backs each point.

Use it for emails, Slack messages, status updates, memos, executive summaries, recommendations and approval requests. It drafts new pieces answer-first, and it reviews existing drafts by finding the buried answer, checking headers are assertions rather than labels, testing groups for MECE and "so what?", and confirming there is a clear ask.

## Install

### Claude Code

```
/plugin marketplace add jonra/minto-pyramid
/plugin install minto-pyramid@minto-pyramid
```

### Claude.ai / Claude Desktop

Download [`skills/minto-pyramid/SKILL.md`](skills/minto-pyramid/SKILL.md), zip the `minto-pyramid` folder, and upload it under **Settings → Capabilities → Skills**.

### Manual

Copy `skills/minto-pyramid/` into `~/.claude/skills/`.

## Use

The skill triggers on its own when you ask Claude to write an email, update or memo, or to "tighten this up", "get to the point" or "restructure this". You can also call it directly:

```
/minto-pyramid:minto-pyramid rewrite this status update: ...
```

## What it covers

- The pyramid: answer → supporting points → evidence → ask
- SCQA openings (Situation, Complication, Question, Answer)
- Grouping rules: complete assertions, one level of abstraction, MECE, 2–5 points
- Ordering logic: importance, time, structure, deductive
- A review workflow and a quick checklist
- Format patterns for email/Slack, status updates, executive summaries and recommendation memos

## Source

Based on Barbara Minto, *The Pyramid Principle*. This repository is an independent summary for use with Claude and is not affiliated with the author or publisher.

## License

[MIT](LICENSE)
