# story-loop

A Claude Agent Skill for writing short-form scripts that do not get skipped, built on the four-beat loop: **stakes, big question, head fake, re-hook**.

No install, no dependencies. One markdown file.

## Install

Claude Code:

```
git clone https://github.com/ZubxVcs/story-loop-skill ~/.claude/skills/story-loop
```

Hermes Agent:

```
git clone https://github.com/ZubxVcs/story-loop-skill ~/.hermes/skills/story-loop
```

Any other harness: drop `SKILL.md` into the folder your agent reads skills from.

## Use

```
> audit this script, mark where viewers skip
> rewrite this hook with the story loop
> turn these product facts into a 30 second narrative
```

Ask for an audit first, a rewrite second. The audit names the exact sentence where retention dies, and any twist that had no planted clue.

## What is inside

- `SKILL.md` - the skill: beat definitions, templates, failure modes, audit mode, rewrite mode, quality gate.
- `example.md` - one flat draft, the audit, then the rewrite.

## Why the loop works

The brain predicts, and prediction is the reward. Stakes switch the prediction machine on, the big question forces the first prediction, the head fake breaks it, and the re-hook starts the next cycle before the previous one closes. One loop holds a clip. Chained loops hold a video.

## License

MIT