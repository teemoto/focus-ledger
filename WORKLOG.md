# Focus Ledger worklog

Append entries in chronological order. Each entry records when the decision was made or recorded, what was decided, and why. Add verification results when they apply.

## 2026-12-28 12:15 PST (UTC−08:00) · Initial product decisions recorded

These decisions predate this worklog. Their exact decision times are unavailable.

| Decision | Why |
| --- | --- |
| Use **Focus Ledger** as the project name. | It was the preferred name and reflects the mix of focus timers and a record of time spent. |
| Ship a free Chrome extension with local storage, no account, and no paid tier. | All core features should be accessible without signup, and browser activity should stay on the device. |
| Support multiple deadline countdowns and one running focus or break timer at a time. | Users can manage several deadlines while working on one timed session. |
| Let each Pomodoro have its own title and categories, with an optional link to a deadline task. Keep quick start available. | Users can recognize sessions in history and tie them to ongoing work while still starting immediately. |
| Use one primary category per session for time totals. | Users can apply multiple labels while each minute is counted once in the category breakdown. |
| Auto-end Pomodoros and ask users to resolve expired deadlines with Extend, Mark failed, or Mark complete. | A focus timer has a known endpoint. Whether a deadline task was finished requires the user's judgment. |
| Save progress across Chrome exits and system restarts. Deadlines keep counting, interrupted Pomodoros restore paused, and browser activity excludes downtime. | Deadlines follow wall-clock time, while the focus and activity reports should reflect confirmed time. |
| Make browser activity opt-in and limit v1 tracking to focus sessions, with site-level reporting. | This answers where focus time went and gives users a clear recording window. |
| Defer gamification to v2. | The first release establishes reliable timers, recovery, and statistics before introducing goals, milestones, or rewards. |
| Keep the GitHub repository public. | The project owner requested public visibility. |

The v1 scope and acceptance scenarios are in [REQUIREMENTS.md](REQUIREMENTS.md).

## 2026-12-28 12:15 PST (UTC−08:00) · Testing and decision records

- Require an automated behavioral test and a separate acceptance check for every new or changed behavior. This checks both the product contract in isolation and the user workflow where the change runs.
- Derive test expectations from requirements and independently chosen examples. This helps tests catch regressions even when an implementation changes or returns a plausible but incorrect result.
- Keep an append-only worklog with timestamps, rationale, and verification results. This preserves how and why the project reached each decision, including later changes.
