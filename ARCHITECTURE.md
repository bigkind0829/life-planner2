# Life Planner Architecture (4-Agent · 7-Skill · Local Dashboard)

> Visual references: this Mermaid map (GitHub / IDE / Obsidian) and [ARCHITECTURE.canvas](ARCHITECTURE.canvas) (interactive Obsidian Canvas).

## System Topology

```mermaid
flowchart LR
    U["Main Agent<br/>(Life Planner · AGENTS.md)"]
    AUTO["Cron Automations<br/>(06:00 Daily · Sun 20:30 Weekly<br/>· 28th 20:00 Monthly Draft)"]
    UI["3-Tab Local Dashboard<br/>(dashboard/ · 시간표·돈·프로젝트)"]

    subgraph CORE["Core Planning Loop (4 Skills)"]
        direction TB
        S_STRAT["/strategy-review<br/>전략 · Rebalance (결재)"]
        S_WEEK["/weekly-plan<br/>주간 자동 롤링 · 0 호출"]
        S_DAY["/daily-plan<br/>일간 06:00 자동 · 0 호출"]
        S_PROJ["/project-manage<br/>자회사 프로젝트 위임"]
    end

    subgraph OPS["System Ops (3 Skills · 0 Subagent Calls)"]
        direction TB
        S_ONB["/onboard-life<br/>프로필 초기 설정"]
        S_AUD["/system-audit<br/>직접 시스템 감사"]
        S_SYNC["/sync-github<br/>프라이버시 안전 Push"]
    end

    subgraph COUNCIL["3-Axis Strategic Council (model: flash)"]
        direction TB
        A_GRD["guardian<br/>가치관 · 건강 · 관계 하한선"]
        A_GRW["growth<br/>커리어 · 재정 · 포트폴리오"]
        A_RAD["world-radar<br/>외부 트렌드 웹 검색"]
    end

    subgraph SUB["Subsidiary Executor (model: flash)"]
        A_PRJ["project-lead<br/>범용 자회사 매니저<br/>(로컬 플레이북 주입)"]
    end

    subgraph DATA["Local Personal Data (.gitignore)"]
        direction TB
        D_PROF["profile/<br/>7개 도메인·기간별 고정일정"]
        D_PLAN["plans/YYYY/<br/>연·분기·월·주·일 SSOT"]
        D_CNCL["council/<br/>위원회 의견·중재 아카이브"]
        D_LOGS["logs/<br/>06:00 자동 아카이브 요약"]
        D_PROJ["projects/*/index.md<br/>프로젝트 SSOT · Next Actions"]
    end

    GCAL["Google Calendar<br/>(읽기: 개인+시험 · 쓰기: [LP] 모바일 알림)"]
    REMOTE["GitHub Remote<br/>(시스템 파일 전용)"]

    U --> S_STRAT & S_WEEK & S_DAY & S_PROJ
    U --> S_ONB & S_AUD & S_SYNC
    AUTO ==>|"06:00 / 일 20:30 / 매월 28일 20:00"| S_DAY & S_WEEK & S_STRAT

    S_STRAT ==>|"병렬 소환 (Rebalance: 2인)"| A_GRD & A_GRW
    S_STRAT ==>|"전략 회의 병렬 소환"| A_RAD
    S_PROJ ==>|"단일 프로젝트 격리 호출"| A_PRJ

    S_DAY & S_WEEK -.->|"P1 충돌 / 2주 미달 / Floor 위반"| S_STRAT

    A_GRD -.-> D_PROF
    A_GRW -.-> D_PROF & D_PROJ
    A_RAD -.-> D_PROF
    A_PRJ -.->|"규칙 읽기 / Next Actions 쓰기"| D_PROJ

    S_STRAT -.-> D_PLAN & D_CNCL & D_PROJ
    S_WEEK -.->|"에이전트 미호출 직접 연동"| D_PLAN & D_PROJ & D_LOGS
    S_DAY -.->|"체크·메모 읽기 → 재편성 & 아카이브"| D_PLAN & D_LOGS
    S_DAY & S_WEEK -.->|"강의 숨김 / 시험만 필터"| GCAL
    S_DAY ==>|"[LP] 오늘 Top 3 종일 카드 푸시"| GCAL

    UI <==>|"체크·메모·재산스냅샷·프로젝트 직접 동기화"| D_PLAN & D_PROF & D_PROJ
    S_ONB -.-> D_PROF
    S_SYNC -.-> REMOTE
```

## Design Contracts

### 1. Subagent Layer (4 Agents, All `model: flash`)
| Agent | File | Role | Read Boundary |
| :--- | :--- | :--- | :--- |
| `guardian` | `.agents/agents/guardian.md` | P0 floor defense & veto warnings | `profile/north-star.md`, `vitality.md`, `connection-joy.md` |
| `growth` | `.agents/agents/growth.md` | Mastery, wealth, and priority ranking | `profile/mastery.md`, `wealth.md`, `projects/*/index.md` summary |
| `world-radar` | `.agents/agents/world-radar.md` | Targeted external signal via web search | `profile/world-radar.md` + `search_web` |
| `project-lead` | `.agents/agents/project-lead.md` | Reusable playbook-driven project manager | Assigned `projects/<slug>/` folder only |

### 2. Autonomous Daily/Weekly Loop & Approval Boundary
- **Daily & Weekly (Automated, 0 Subagent Calls)**:
  - User interacts via `dashboard/` (`localhost`) to toggle `[x]` completed, `[-]` skipped, ahead-of-schedule weekly checkmarks, and one-line exception notes — writing directly to `plans/YYYY/*.md` (zero duplicate DB, 100% Obsidian-compatible).
  - At **06:00 Asia/Seoul** (or Catch-up when PC wakes), Antigravity reads yesterday's checkmarks, weekly pool checkmarks, exception notes, and Google Calendar, auto-archives `logs/YYYY-MM/`, picks **Today's Top 3** (no rigid hourly timetables — exact times only for fixed appointments/exams), rolls forward the active weekly checklist, and pushes **1 clean All-Day `[LP] 오늘 Top 3` card** to Google Calendar for mobile viewing (Option A).
- **Auto-Defer vs. P1 Approval Boundary**:
  - `P2–PN` overflow auto-defers transparently (2–3 lines in `## Auto-Adjustment Log`).
  - `P1` (`[핵심]`) shortfall NEVER silently drops: sets `needs_approval: true` and raises a red Approval Banner in `dashboard/` for user decision (`/strategy-review` Rebalance Mode).
- **No Global `exam` Mode**: High-intensity periods are expressed cleanly via date-bounded fixed commitments in `profile/schedule-constraints.md` and `weekly_quota_hours: 0` approved in `/strategy-review`.
- **Read-Only School Calendar**: Never modifies or deletes external school calendar events; hides lectures from daily plans by default while allowing read-only lookup during exam planning.

### 3. Privacy Separation
- System files (`.agents/`, `AGENTS.md`, `ARCHITECTURE.*`, `dashboard/`, `templates/`, `README.md`) contain **zero** personal project names or private details and sync to GitHub.
- Personal folders (`profile/`, `plans/`, `logs/`, `council/`, `projects/`) stay strictly local via `.gitignore`.
