---
id: "YYYY-MM-DD"
period: "daily"
parent_id: "YYYY-W01"
status: "active"
start_date: "YYYY-MM-DD"
end_date: "YYYY-MM-DD"
progress: 0
domains:
  - vitality
  - mastery
floors_ok: true
needs_approval: false
buffer_ratio: 0.20
updated_at: "YYYY-MM-DD"
---

# YYYY-MM-DD Daily Pick (주간 할 일 + 오늘의 Top 3)

## Auto-Adjustment Log

- *(Automatic carry-overs, ahead-of-schedule deductions, or P2–PN deferrals from 06:00 auto-replan. If `needs_approval: true`, state the exact P1 capacity shortfall and options here.)*

## Today's Top 3 (Flexible — No Rigid Timetable)

> 시간표 없이 **진짜 고정 일정(약속·시험)**만 시간을 적고, 오늘 끝낼 **Top 3(2–3개 + 선택 1개)**는 편한 시간에 자유롭게 실행합니다. Status synced with `dashboard/`: `[ ]` pending, `[x]` completed, `[-]` skipped. Tag must-not-miss tasks with `[핵심]`.

| Slot | Priority | Task | Status |
| :--- | :---: | :--- | :---: |
| 고정 HH:MM | P0 | Genuine fixed commitment / exam / appointment *(omit if none)* | [ ] |
| 자유 | P1 | **[핵심]** Top 1 priority task from this week's pool | [ ] |
| 자유 | P1 | Top 2 priority task | [ ] |
| 자유 | P0/P2 | Top 3 task (e.g., workout / project micro-action) | [ ] |
| 여유 시 | P2 | *(Optional bonus item)* | [ ] |
| P0 하한 | P0 | 수면 7h+ 확보 | [ ] |

## Deferred / Overflow (Left in Weekly Pool)

- *(Remaining weekly items staying in `plans/YYYY/weekly/YYYY-Www.md` for later this week)*

## Quick Notes / Ad-Hoc Changes

- *(User exception notes from dashboard or chat — read by the next 06:00 auto-replan)*
