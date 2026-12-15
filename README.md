# lark-workflow-standup-report (English Translation)

English translation of the official Feishu / Lark **lark-workflow-standup-report** agent skill, published by open.feishu.cn.

## What this skill does

Schedule and to-do digest: orchestrates `calendar +agenda` and `task +get-my-tasks` to generate a summary of a given date's schedule and unfinished tasks. Ideal for questions about today's, tomorrow's, or this week's plans.

Typical trigger phrases:

- "What's on today" / "today's schedule and to-dos"
- "Any meetings tomorrow" / "tomorrow's schedule and unfinished tasks"
- "What do I need to do today" / "morning digest"
- "Kick-off digest" / "standup report"
- "What else is planned this week"

## Requirements

- [lark-cli](https://github.com/larksuite/cli) must be installed (`npx @larksuite/cli@latest install`)
- User identity only - complete authorization first: `lark-cli auth login --domain calendar,task`
- Read `../lark-shared/SKILL.md` before using this skill - it covers authentication and permission handling

## Install

```bash
npx skills add https://open.feishu.cn/lark-cli/skills/regular
```

## Repository structure

- `README.md` - this file
- `skills/lark-workflow-standup-report/SKILL.md` - the translated skill instructions

The translated `SKILL.md` links to `../lark-shared/SKILL.md`, `../lark-calendar/SKILL.md`, and `../lark-task/SKILL.md`. Those sibling skills are not part of this translation; find them in the source repository below.

## Source

- Original (Chinese): https://github.com/larksuite/cli/blob/main/skills/lark-workflow-standup-report/SKILL.md