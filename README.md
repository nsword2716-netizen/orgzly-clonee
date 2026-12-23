# Orgzly Clone — Skeleton

An Android Studio project skeleton (Kotlin + Jetpack Compose + Room + Glance)
implementing the org-mode task model, a home-screen agenda widget, and habit
tracking with streaks — the two features you asked for, built on top of a
working data layer.

## What's here

- **Data layer** (`data/`): `Task` (TODO/DOING/WAITING/DONE/CANCELLED states,
  priority A/B/C, tags, scheduled/deadline dates, a repeater rule string,
  clock-in/out time tracking) and `Habit` / `HabitLog` entities, backed by Room.
- **Habit tracking** (`habit/`):
  - `HabitRepository.computeStreak()` — current streak, best streak, and
    whether today is done, respecting daily/weekly/custom-day frequencies.
  - `HabitScreen` — a Compose list of habit cards with streak chips and a
    tap-to-complete toggle.
- **Home-screen widget** (`widget/AgendaWidget.kt`): a Glance widget (modern,
  Compose-based — no RemoteViews boilerplate) showing up to 5 tasks due or
  scheduled today, refreshing every 30 minutes via `updatePeriodMillis`.
- **MainActivity**: wires the above together into a runnable (if minimal) app.

## Opening it

1. Open the `orgzly-clone/` folder in Android Studio (Koala or newer).
2. Let Gradle sync — it will pull Compose, Room, Glance, and WorkManager from
   Google/Maven Central (requires network).
3. Run on a device/emulator with API 26+.

## What's intentionally stubbed

- No "Add Habit" dialog yet — `MainActivity.onAddHabit` is a TODO.
- No org file import/export or git sync — the suggestion list from our
  conversation (git-based sync, markdown interop, agenda across files,
  quick-capture widget, full-text search) isn't implemented here; this
  skeleton gives you a clean place to add each one:
  - Git sync → a `SyncRepository` that shells out to JGit or `libgit2`,
    parsing/serializing `Task` to/from org syntax.
  - Quick-capture widget → a second, tiny Glance widget with a single
    "+ Capture" button that launches a transparent capture Activity.
  - Agenda across files → already supported structurally via `notebookFile`
    on `Task`; the DAO just needs a `GROUP BY notebookFile` view.
  - Full-text search → add a Room `FTS4` virtual table over `Task.title`.
- No notification/reminder scheduling for habit reminders yet, though
  `Habit.reminderHour/Minute` fields are already there to hang a
  WorkManager/AlarmManager job off of.

## Habit streak logic, briefly

`computeStreak()` walks backward from today, counting consecutive "expected"
days (every day for DAILY, matching weekdays for CUSTOM_DAYS) that have a
completion log. Today not being done yet doesn't break the streak — it just
isn't counted until you tap it. Best streak is computed by scanning the full
log history for the longest run of consecutive days.
