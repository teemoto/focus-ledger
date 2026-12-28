# Focus Ledger v1 requirements

Focus Ledger is a free Chrome extension for setting task deadlines, running Pomodoros, and reviewing how time was spent. A single task can have a deadline and several focus sessions. All features work without an account or subscription.

## 1. Deadline tasks

- Create a task with a required title and either a duration, such as **2 days**, or a specific due date and time. Show the due date and remaining time. Support multiple active deadlines.
- Let users mark a task complete before its deadline. At expiry, move it to **Needs review** and show **Extend**, **Mark failed**, and **Mark complete**.
- Extending sets a new future deadline and reactivates the same task. An expired task stays in **Needs review** until the user chooses an outcome.
- Send a Chrome notification at expiry when available. Keep the outcome actions available in the extension even if the alert is dismissed or delayed.

## 2. Pomodoro sessions

- Start a 25-minute focus session in one click. Let users choose a custom duration, pause, resume, or stop early. Allow one running focus or break timer at a time.
- Give each session an optional title, task link, and one or more categories. Users can set or edit these before starting, during the session, or in history. Display the title on the timer and in history.
- A linked session inherits the task's categories and primary category at the time of linking. Users can override these for the session. Standalone sessions have the same naming and categorization controls.
- At zero, end and log the session automatically, notify the user, and offer an optional five-minute break that starts on demand. A stopped session keeps its elapsed focus time and is recorded as stopped. Finishing a session leaves the linked task available for the user to complete separately.

## 3. Categories

- Create, rename, and archive user-defined categories. Archived categories remain visible on historical records.
- Allow multiple categories on tasks and Pomodoros. The first category is the default primary category, and users can change it.
- Attribute each session's focus minutes to its primary category once. Show sessions without categories under **Uncategorized**.

## 4. Dashboard and history

- Offer **Today**, **Last 7 days**, and **Last 30 days** views in local time. Count completed and failed tasks by outcome date and finished Pomodoros by completion date.
- Show total focus minutes and focus minutes per category. Count elapsed focus intervals in the selected period, including time saved from sessions stopped early. Exclude breaks, paused intervals, unobserved downtime, and elapsed deadline time.
- Provide task and Pomodoro history with titles, categories, outcomes and, where applicable, recorded focus duration. Let the user open the linked task from a session.

## 5. Browser activity

- Make tracking opt-in and request Chrome's tab permission when the user enables it. For v1, track only during active focus sessions.
- Attribute time to the active eligible web tab in the focused Chrome window. End the interval when the active tab, site, or focused window changes. Suspend tracking while Chrome is unfocused, the machine is idle or locked, or the session is paused. Exclude incognito, internal browser pages, excluded sites, and unobserved downtime.
- Provide a site breakdown with duration and each site's share of eligible tracked browser time in the selected session or dashboard period. Show a site-level tab-switch timeline in the current session. Store domain and timing data without full URLs or page titles.
- Provide controls to pause tracking independently of the timer, adjust the idle cutoff, exclude sites, and clear activity history. Explain in the UI and Chrome Web Store listing what gets tracked and how the percentages are calculated.

## 6. Recovery and privacy

- Persist tasks, deadlines, timer state, categories, history, and settings in local Chrome extension storage. Closing the toolbar popup leaves timers running.
- Save a deadline as an absolute timestamp. When Chrome starts, restore pending alarms and move expired deadlines to **Needs review**. Deliver missed expiry notifications when Chrome can run again and prevent duplicate notifications or outcome records.
- Save Pomodoro progress at each state change and periodically while running. After a full Chrome exit, system restart, or a detected sleep interruption, restore an interrupted focus session paused at its last confirmed remaining time. Let the user resume or stop it. Preserve already finished sessions.
- Preserve recorded browser activity across restarts and close out interrupted intervals at the last confirmed observation. Explain that history belongs to the current Chrome profile and that uninstalling the extension removes its local data.
- Ship as a free, local-first Chrome extension with no account, ads, paid tier, or backend. Disclose local data handling in a privacy policy and the Chrome Web Store listing.

## 7. Main screens

- **Toolbar popup** has a one-click **Start focus** action, **New countdown**, the running timer, and tasks awaiting review.
- **Dashboard** holds history, category management, stats, and browser activity. Tracking controls and privacy settings are reachable from the dashboard.

## 8. Release acceptance scenarios

1. Create “Finish this course” with a two-day countdown. Close Chrome past the deadline and reopen it. The task appears once in **Needs review**. Extending it returns the same task to active with the new deadline.
2. Start “Watch module 3,” link it to the course, and give it two categories. Let it finish. History shows one completed Pomodoro, its title and categories, and one allocation of focus minutes to the primary category. The course task stays active.
3. Restart the system with a Pomodoro underway. Reopen Chrome and resume from the last saved remaining time. Verify the interruption adds zero focus minutes and zero browser activity.
4. Track 18 minutes on a course site and 12 minutes on Docs during focus sessions. The breakdown shows 60% and 40%. Switching to another app or incognito adds no tracked time. Denying the optional tab permission leaves timers and task stats usable.
5. Stop a focus session early. Its recorded focus time appears in category totals, and the finished Pomodoro count stays the same. Clear browser activity and verify that task and Pomodoro history remains available.

## Beyond v1

V2 candidates include optional weekly task and focus goals, milestones, task checkpoints, and cosmetic rewards. All-day browser activity, cross-device sync, and backups remain future scope.

## Chrome references

- [Alarms and device sleep](https://developer.chrome.com/docs/extensions/reference/api/alarms)
- [Extension storage](https://developer.chrome.com/docs/extensions/reference/api/storage)
- [Tabs and permissions](https://developer.chrome.com/docs/extensions/reference/api/tabs)
- [Window focus](https://developer.chrome.com/docs/extensions/reference/api/windows)
- [Idle detection](https://developer.chrome.com/docs/extensions/reference/api/idle)
- [Chrome Web Store Limited Use policy](https://developer.chrome.com/docs/webstore/program-policies/limited-use)
