---
name: lark-workflow-standup-report
version: 1.0.0
description: "Schedule and to-do summary: orchestrates calendar +agenda and task +get-my-tasks to produce a summary of the schedule and unfinished tasks for a given date. Use for understanding today's / tomorrow's / this week's plans."
metadata:
  requires:
    bins: ["lark-cli"]
---

# Schedule and To-Do Summary Workflow

**CRITICAL — Before starting, you MUST first read [`../lark-shared/SKILL.md`](../lark-shared/SKILL.md) with the Read tool; it contains authentication and permission handling**

## Applicable Scenarios

- "What's on today" / "Today's schedule and to-dos"
- "What meetings do I have tomorrow" / "Tomorrow's schedule and unfinished tasks"
- "Show me what I need to do today" / "Morning briefing"
- "Kick-off summary" / "standup report"
- "What's left on my plate this week"

## Prerequisites

Only the **user identity** is supported. Make sure authorization is done before running:

```bash
lark-cli auth login --domain calendar,task
```

## Workflow

```
{date} --+--> calendar +agenda [--start/--end]              --> schedule list (meetings / events)
         +--> task +get-my-tasks --complete=false [--due-end] --> unfinished to-do list
                     |
                     v
              AI summary (time conversion + conflict detection + sorting) --> digest
```

### Step 1: Fetch the schedule

```bash
# Today (default, no extra parameters needed)
lark-cli calendar +agenda

# Explicit date range (must be ISO 8601; natural language such as "tomorrow" is not supported)
lark-cli calendar +agenda --start "2026-03-26T00:00:00+08:00" --end "2026-03-26T23:59:59+08:00"
```

> **Note**: `--start` / `--end` only accept ISO 8601 format (e.g., `2026-01-01` or `2026-01-01T15:04:05+08:00`) and Unix timestamps. Natural language such as `"tomorrow"` or `"next monday"` is **NOT** supported. The AI must compute the target date from the current date itself.

Output includes: event_id, summary, start_time (timestamp + timezone), end_time, free_busy_status, self_rsvp_status.

### Step 2: Fetch unfinished to-dos

```bash
# Default pending summary: unfinished tasks MUST be filtered explicitly (max 20 items)
lark-cli task +get-my-tasks --complete=false

# Only unfinished tasks due before a given date (recommended for summaries; reduces data volume)
lark-cli task +get-my-tasks --complete=false --due-end "2026-03-27T23:59:59+08:00"

# Fetch ALL unfinished tasks (when there are more than 20)
lark-cli task +get-my-tasks --complete=false --page-all
```

> **Note**: without `--complete`, `+get-my-tasks` returns **both completed and unfinished tasks**, which would present completed tasks as "to-dos" in the summary. For pending-only scenarios such as standups / daily reports you **MUST** pass `--complete=false` explicitly -- do not omit it.
>
> Filtering is also advisable for data-volume reasons:
> - Use `--due-end` to keep only tasks due before the target date
> - If tasks without a due date are also needed, you may omit `--due-end`, but the AI summary should only show those **created within the last 30 days**, folding the rest into "N other historical to-dos"

### Step 3: AI summary

Combine the results of Step 1 and Step 2 and output them in the following structure:

```
## {date} Summary ({YYYY-MM-DD Weekday})

### Schedule
| Time | Event | Organizer | Status |
|------|------|--------|------|
| 09:00-10:00 | Product requirements review | Alice | Accepted |
| 14:00-15:00 | Technical design discussion | Bob | Needs action |

### To-Dos
- [ ] {task_summary} (due: {due_date})
- [ ] {task_summary}

### Wrap-up
- {n} meetings and {m} to-dos in total
- Conflict alerts: {list events whose times overlap}
- Free slots: {free_slots} (derived from the schedule)
```

**Data handling rules:**

1. **Time conversion**: the API returns Unix timestamps; convert them to `HH:mm` according to the `timezone` field (usually `Asia/Shanghai`)
2. **RSVP status mapping**:
   | API value | Display text |
   |--------|---------|
   | `accept` | Accepted |
   | `decline` | Declined |
   | `needs_action` | Needs action |
   | `tentative` | Tentative |
3. **Schedule sorting**: ascending by start time
4. **Conflict detection**: after sorting by time, check whether adjacent events overlap (previous end_time > next start_time); if so, list the conflict groups in the wrap-up
5. **Declined events**: mark as "Declined" but exclude them from busy periods and conflict detection
6. **To-do sorting**: ascending by due time; mark overdue items "Overdue"; items with no due date go last

## Permission Table

| Command | Required scope |
|------|-----------|
| `calendar +agenda` | `calendar:calendar.event:read` |
| `task +get-my-tasks` | `task:task:read` |

## References

- [lark-shared](../lark-shared/SKILL.md) -- authentication, permissions (required reading)
- [lark-calendar](../lark-calendar/SKILL.md) -- detailed usage of `+agenda`
- [lark-task](../lark-task/SKILL.md) -- detailed usage of `+get-my-tasks`