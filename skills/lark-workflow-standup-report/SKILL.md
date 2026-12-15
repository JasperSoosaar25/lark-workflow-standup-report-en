---
name: lark-workflow-standup-report
version: 1.0.0
description: "Schedule and to-do digest: orchestrates calendar +agenda and task +get-my-tasks to generate a summary of a given date's schedule and unfinished tasks. Use for questions about today's, tomorrow's, or this week's plans."
metadata:
  requires:
    bins: ["lark-cli"]
---

# Schedule and To-do Digest Workflow

**CRITICAL - Before starting you MUST first read [`../lark-shared/SKILL.md`](../lark-shared/SKILL.md) with the Read tool; it contains authentication and permission handling.**

## Applicable scenarios

- "What's on today" / "today's schedule and to-dos"
- "Any meetings tomorrow" / "tomorrow's schedule and unfinished tasks"
- "What do I need to do today" / "morning digest"
- "Kick-off digest" / "standup report"
- "What else is planned this week"

## Prerequisites

**user identity only**. Make sure authorization is complete before running:

```bash
lark-cli auth login --domain calendar,task
```

## Workflow

```
{date} --+-> calendar +agenda [--start/--end]               --> schedule list (meetings/events)
         +-> task +get-my-tasks --complete=false [--due-end]  --> unfinished to-do list
                     |
                     v
              AI summarization (time conversion + conflict detection + sorting) --> digest
```

### Step 1: Get the schedule

```bash
# Today (default, no extra parameters needed)
lark-cli calendar +agenda

# Specific date range (must use ISO 8601 format; natural language such as "tomorrow" is NOT supported)
lark-cli calendar +agenda --start "2026-03-26T00:00:00+08:00" --end "2026-03-26T23:59:59+08:00"
```

> **Note**: `--start` / `--end` only accept ISO 8601 format (such as `2026-01-01` or `2026-01-01T15:04:05+08:00`) and Unix timestamps. Natural language such as `"tomorrow"` or `"next monday"` is **not** supported. The AI must compute the target date itself from the current date.

Output includes: event_id, summary, start_time (timestamp + timezone), end_time, free_busy_status, self_rsvp_status.

### Step 2: Get unfinished to-dos

```bash
# Default pending digest: unfinished tasks MUST be filtered explicitly (max 20 items)
lark-cli task +get-my-tasks --complete=false

# Only unfinished tasks due before a given date (recommended for digest scenarios, reduces data volume)
lark-cli task +get-my-tasks --complete=false --due-end "2026-03-27T23:59:59+08:00"

# Fetch all unfinished tasks (when there are more than 20)
lark-cli task +get-my-tasks --complete=false --page-all
```

> **Note**: `+get-my-tasks` without `--complete` returns **both completed and unfinished tasks**, which would put finished tasks into the digest as "to-dos". For pending summaries such as standups and daily reports you **must** pass `--complete=false` explicitly; do not omit it.
>
> Filtering is also recommended for data-volume reasons:
> - Use `--due-end` to keep only tasks due before the target date
> - If tasks without a due date also matter, you may omit `--due-end`, but when summarizing only show **tasks created within the last 30 days** and fold the rest into "N other older to-dos"

### Step 3: AI summarization

Merge the results of Step 1 and Step 2 and output them in the following structure:

```
## {date} digest ({YYYY-MM-DD Weekday})

### Schedule
| Time | Event | Organizer | Status |
|------|-------|-----------|--------|
| 09:00-10:00 | Product requirements review | Zhang San | Accepted |
| 14:00-15:00 | Technical design discussion | Li Si | Needs action |

### To-dos
- [ ] {task_summary} (due: {due_date})
- [ ] {task_summary}

### Wrap-up
- {n} meetings and {m} to-dos in total
- Conflict alerts: {list schedule entries whose times overlap}
- Free slots: {free_slots} (inferred from the schedule)
```

**Data-processing rules:**

1. **Time conversion**: the API returns Unix timestamps; convert them to `HH:mm` format using the `timezone` field (usually `Asia/Shanghai`)
2. **RSVP status mapping**:
   | API value | Display text |
   |-----------|--------------|
   | `accept` | Accepted |
   | `decline` | Declined |
   | `needs_action` | Needs action |
   | `tentative` | Tentative |
3. **Schedule sorting**: sort ascending by start time
4. **Conflict detection**: after sorting by time, check adjacent schedule entries for overlaps (previous end_time > next start_time); if any, list the conflict groups in the wrap-up
5. **Declined entries**: mark them "Declined" but exclude them from busy periods and conflict detection
6. **To-do sorting**: sort ascending by due date, mark overdue ones "Overdue", and put tasks without a due date last

## Permission table

| Command | Required scope |
|---------|----------------|
| `calendar +agenda` | `calendar:calendar.event:read` |
| `task +get-my-tasks` | `task:task:read` |

## References

- [lark-shared](../lark-shared/SKILL.md) - authentication, permissions (required reading)
- [lark-calendar](../lark-calendar/SKILL.md) - detailed `+agenda` usage
- [lark-task](../lark-task/SKILL.md) - detailed `+get-my-tasks` usage