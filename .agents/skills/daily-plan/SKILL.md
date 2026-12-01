---
name: daily-plan
description: Tactical Auto-Replanner for lightweight daily Top 3 picks and rolling weekly checklist updates (06:00 automated or catch-up). Reads dashboard checkmarks, weekly pool checkmarks, exception notes, and Google Calendar; auto-archives logs; avoids rigid hourly timetables while enforcing ≤100% weekly cap with P2-PN auto-defer and P1 approval banner. Runs with 0 subagent calls.
---

# Daily Plan (Lightweight Today's Top 3 & Rolling Weekly Sync)

Run ultra-lightweight daily Top 3 selection & rolling weekly checklist sync with **0 subagent calls**. Respect user autonomy — **never generate rigid hour-by-hour timetables** for flexible tasks; list exact times ONLY for genuine fixed commitments (exams, personal appointments). No mandatory evening check-in conversation — the user checks boxes in `dashboard/` (or Obsidian) and only messages for unexpected changes.

## Speed & Isolation Rule

Do **NOT** summon any council subagents or `project-lead` here. Read ONLY:
- Active Weekly plan: `plans/YYYY/weekly/YYYY-Www.md` (including `## Upcoming Tasks (Check Ahead)` for `[x]` ahead-of-schedule items)
- Previous day's Daily plan: `plans/YYYY/daily/YYYY-MM-<prev>.md` (checkmarks `[x]`/`[ ]`/`[-]` and `## Quick Notes / Ad-Hoc Changes`)
- `profile/schedule-constraints.md` (date-bounded fixed commitments & calendar filtering rules)
- `profile/vitality.md` (P0 survival floor only)
- `## Next Actions` from active funded `projects/*/index.md` (`status: "active"`, `weekly_quota_hours > 0`, or `today >= next_quota_date` — if `next_quota_date` is reached, auto-promote `weekly_quota_hours` to `next_weekly_quota_hours`, reset both `next_*` fields to `null`, and log 1 line in `## Auto-Adjustment Log`)
- Google Calendar (`gcalendar readonly events --start YYYY-MM-DDT00:00:00+09:00 --end <next-day>T00:00:00+09:00 --max 50 --json`): personal `primary` events + school calendar **exams/assessments only** (hide regular lectures by default while preserving original calendar untouched).

## Modes

### Mode A: Morning Auto-Replan & Rolling Weekly Sync (06:00 Automated or Catch-Up)

1. **Ingest Yesterday's Checkmarks & Notes (Graceful Absence Recovery)**:
   - Inspect yesterday's daily plan (`[x]` done, `[ ]` incomplete, `[-]` skipped) and `## Quick Notes / Ad-Hoc Changes`.
   - If multiple days were missed, **never scold** — cleanly reset to today and triage only still-relevant items.
   - Auto-archive a concise summary of yesterday's completed/deferred items to `logs/YYYY-MM/YYYY-MM-<prev>-checkin.md` matching `templates/logs/daily-checkin.md` (no chat check-in required; keep monthly log folders tidy).
2. **Deduct Ahead-of-Schedule Weekly Items**:
   - Inspect `## Upcoming Tasks (Check Ahead)` in the active Weekly plan. Any item checked `[x]` early is deducted from today's/this week's remaining workload and noted in `## Auto-Adjustment Log`.
3. **Pick Today's Top 3 (`≤ 100%` Realistic Load + ~20% Buffer — No Rigid Timetable)**:
   - List **genuine fixed commitments** (`고정 HH:MM` — exams, personal calendar appointments) and P0 survival floors (sleep 7h+, workout count) first.
   - Select **2–3 flexible tasks (`자유`)** (plus at most 1 optional `여유 시` item) strictly in **Priority Stack order (`P1 → P2 → ... → PN`)** from the active weekly pool so the user can do them in any order/time they prefer. Tag must-not-miss tasks with `[핵심]`.
   - **Auto-Deferral vs. P1 Approval Boundary**:
     - If weekly workload exceeds 100% capacity, automatically defer **`P2–PN`** items bottom-up into `## Deferred / Overflow` and log a crisp 2–3 line explanation in `## Auto-Adjustment Log`.
     - If **`P1` (`[핵심]`)** items physically cannot fit into this week without breaking P0 floors, **NEVER silently drop `P1`**: schedule the safest `P0 + P1` subset, set `needs_approval: true` in YAML frontmatter (on both Daily and Weekly plans), and write a clear **Approval Request** in `## Auto-Adjustment Log` listing the exact shortfall and 2–3 concrete drop/defer options.
4. **Write Today's Daily Pick & Roll Forward Weekly Checklist**:
   - Write `plans/YYYY/daily/YYYY-MM-DD.md` matching `templates/plans/daily.md` (`## Today's Top 3 (Flexible — No Rigid Timetable)` with `| Slot | Priority | Task | Status |` and `[ ]` so `dashboard/` renders clickable checkboxes immediately).
   - Update `plans/YYYY/weekly/YYYY-Www.md` (rolling update: sync `## Auto-Adjustment Log`, check off completed items in `## Upcoming Tasks (Check Ahead)`, and update `progress` & `needs_approval`).
5. **Sync Single All-Day Top 3 Card to Google Calendar (Mobile View — Option A)**:
   - Read existing events for `YYYY-MM-DD` via `gcalendar readonly events --start YYYY-MM-DDT00:00:00+09:00 --end <next-day>T00:00:00+09:00 --max 50 --json`.
   - Push **ONLY 1 All-Day summary card** (`--cal primary --all-day --start YYYY-MM-DD --end <next-day> --transparency transparent --color 9 --send-updates none`) with summary `[LP] 오늘 Top 3: <item1> · <item2> · <item3>` and full Top 3 details in `--description`.
   - **Zero-Clutter & Safety Rules**: NEVER push rigid hourly blocks or multiple daily alarms; skip if an identical `[LP]` all-day card already exists for `YYYY-MM-DD`; NEVER add attendees, NEVER modify/delete non-`[LP]` personal events, and NEVER touch external read-only school calendars. *(If `gcalendar` fails or is unavailable, log a 1-line note in `## Auto-Adjustment Log` and continue.)*

### Mode B: Live Mid-Day Reschedule & Ad-Hoc Exception

When the user mentions an unexpected appointment, fatigue, or schedule change (in chat or via dashboard Quick Notes):
1. Absorb the disruption inside today's 20% buffer first, then defer the **lowest-priority (`PN` upward)** blocks from today's timetable so total scheduled time stays `≤ 100%`.
2. **Never sacrifice P0 survival floors silently** — if the disruption threatens P0 or `P1`, set `floors_ok: false` or `needs_approval: true` and ask which item to drop/defer (or offer `/strategy-review` Rebalance Mode).
3. Update `plans/YYYY/daily/YYYY-MM-DD.md` immediately and append a timestamped line under `## Quick Notes / Ad-Hoc Changes`.
