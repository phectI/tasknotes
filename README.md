# <img src="tasknotes-gradient.svg" width="32" height="32" style="vertical-align: middle;"> TaskNotes for Obsidian

A task management plugin for Obsidian. Each task is a separate Markdown note, and the task list, Kanban, calendar and agenda views are [Obsidian Bases](https://help.obsidian.md/bases) views.

## Custom tweaks in this fork

This is a personal fork of [callumalpass/tasknotes](https://github.com/callumalpass/tasknotes). The `custom` branch is upstream plus the changes below, kept as small as possible so upstream releases can be merged in. Everything else behaves exactly like upstream.

### 1. Google Calendar export: only sync tasks with a scheduled time

**Why:** Upstream exports every task that has a scheduled or due date, often as all-day events. I only want real time commitments in Google Calendar, so a task appears there only once I've given it a start time and a duration.

**How to use:** Settings → TaskNotes → Calendars & integrations → Export tasks to Google Calendar → **Only sync tasks with a scheduled time**. It's off by default, so export behaves like upstream until it's turned on. Run **Sync all tasks** once after turning it on to clean up existing events.

**Behavior:**
- A task is exported only if it has a scheduled date *with a time* and a time estimate above zero, and isn't archived.
- The event is a timed event that starts at the scheduled time and lasts for the time estimate. This overrides the **Sync trigger** and **Create as all-day events** settings, and reminders are based on the scheduled time.
- Events are Busy unless the task's `availability` says otherwise (see tweak 2).
- When a task stops qualifying (its time or its estimate is removed), its linked event is deleted, even when **Delete event on task delete** is off. That setting still applies as usual when a task file is deleted.
- Recurring tasks stay timed: the series keeps its start date and takes its time of day from the scheduled time. Removing the time removes the series and any detached exception.
- Tasks edited while Obsidian was closed are caught up on startup, and **Sync all tasks** also removes events for linked tasks that no longer qualify.

**How it works:** `TaskCalendarSyncService.isTaskCalendarEligible()` checks the new `googleCalendarExport.onlyScheduledTime` setting first. `shouldCreateAsAllDay()` makes the all-day setting ignored while it's on. Clean-up goes through `removeIneligibleTaskEvent()`, which waits for any event still being created and then deletes with a `force` flag that skips the task-deletion preference. Failed deletions use upstream's retry queue. Tests: `tests/services/TaskCalendarSyncService.scheduled-time.test.ts`.

### 2. Per-task Google Calendar availability (`availability: free | busy`)

**Why:** Upstream only has one global switch (**Show all-day task events as free**). Some tasks should block my calendar and others shouldn't, whatever their type.

**How to use:** Add this to a task's frontmatter:

```yaml
availability: free   # or: busy
```

**Behavior:**
- `free` exports the event as Free (transparent), and `busy` exports it as Busy (opaque), for both timed and all-day events.
- Without the property, upstream's default applies: all-day events follow **Show all-day task events as free**, and timed events are Busy. Other values are ignored.
- Changing the property re-syncs the event, and TaskNotes keeps the property when it rewrites the task's frontmatter.

**How it works:** `FieldMapper` reads and writes the fixed `availability` key into `TaskInfo.availability`. `getTaskEventTransparency()` checks it before the global default, and it's part of the sync fingerprint so changes are detected. The property name isn't configurable through field mapping.

### 3. Long task titles: filenames trimmed to a safe byte length

**Why:** With title-based filenames, a very long title (especially in Chinese or other scripts that use 3 bytes per character) can go past the filesystem's 255-byte filename limit, and creating the task fails. Upstream doesn't trim filenames.

**Behavior:**
- Title-based filenames are cut to at most 241 bytes in UTF-8 (`MAX_TASK_FILENAME_LENGTH`), always between whole characters, so a multi-byte character is never split.
- When a name is taken, the `-2`, `-3` … suffix fits inside the same limit.
- The full title is still saved in the task's title property, and TaskNotes shows its usual "filename was shortened" notice.

**How it works:** `truncateUtf8Bytes()` in `src/utils/filenameGenerator.ts` is used by `generateUniqueFilename()`, and `getTaskFilenameNotice()` recognises a byte-trimmed name as shortened. Tests: `tests/unit/utils/filenameGenerator.uuid.test.ts` and `tests/unit/issues/issue-643-erroneous-filename-shortened-message.test.ts`.

### 4. Installable build on every push to `custom`

**Why:** My tweaks aren't in the community plugin release, so I install this fork by hand. Each push to `custom` builds the plugin on GitHub, so I can download a ready-to-install copy instead of building it locally.

**How to use:** After pushing to `custom`, open the **Test Suite** run in GitHub Actions and download the `plugin-build` artifact. Copy `main.js`, `manifest.json` and `styles.css` into `<vault>/.obsidian/plugins/tasknotes/`, replacing the old files, then reload Obsidian.

**How it works:** `custom` is added to the push branches in `.github/workflows/test.yml`. The workflow's `build-test` job builds the plugin and uploads the artifact. It doesn't wait for the test job (`needs: test` is removed), so the download is ready in about 2 minutes instead of about 10. The tests still run alongside it, so check the run's result before trusting a build.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/callumalpass/tasknotes/main/media/readme/hero-dark.png">
  <img alt="TaskNotes Task List view beside the week calendar in Obsidian" src="https://raw.githubusercontent.com/callumalpass/tasknotes/main/media/readme/hero-light.png">
</picture>

Documentation: [tasknotes.dev](https://tasknotes.dev/)

> [!NOTE]
> **TaskNotes is also available in Beta on the web, iPhone and Android.** [Open TaskNotes on the web](https://app.tasknotes.dev/), [download it from the App Store](https://apps.apple.com/app/tasknotes/id6797168033) or [get it on Google Play](https://play.google.com/store/apps/details?id=dev.tasknotes.app). To use it with the tasks in your vault, sync the vault with [mdbase Connect](https://mdbase.dev/downloads/), which needs an mdbase Connect account. See [Use TaskNotes App with your vault](https://tasknotes.dev/guides/tasknotes-app/).

## Overview

Each task is a Markdown note. Its status, dates, projects and other properties are stored in YAML frontmatter, and the rest of the note is ordinary Markdown.

The views are `.base` files in `TaskNotes/Views/`. You can change their filters, sorting and grouping in the Bases UI, edit the files directly, or copy them to make new views.

There is no separate database, so other tools and scripts can read and edit tasks. Property names are configurable, and extra frontmatter fields you add to tasks can be used in Bases.

## Views

<table>
  <tr>
    <td width="50%">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/callumalpass/tasknotes/main/media/readme/task-list-dark.png">
        <img alt="Task List view" src="https://raw.githubusercontent.com/callumalpass/tasknotes/main/media/readme/task-list-light.png">
      </picture>
      <p><b>Task List</b>. The default file includes Today, Inbox, Overdue, This Week and Not Blocked views.</p>
    </td>
    <td width="50%">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/callumalpass/tasknotes/main/media/readme/kanban-dark.png">
        <img alt="Kanban board" src="https://raw.githubusercontent.com/callumalpass/tasknotes/main/media/readme/kanban-light.png">
      </picture>
      <p><b>Kanban</b>. Columns can be grouped by status or any other property, with optional swimlanes.</p>
    </td>
  </tr>
  <tr>
    <td width="50%">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/callumalpass/tasknotes/main/media/readme/calendar-dark.png">
        <img alt="Week calendar" src="https://raw.githubusercontent.com/callumalpass/tasknotes/main/media/readme/calendar-light.png">
      </picture>
      <p><b>Calendar</b>. Shows scheduled and due tasks, recurring instances, tracked time, timeblocks and calendar subscriptions. Tasks can be dragged to reschedule them.</p>
    </td>
    <td width="50%">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/callumalpass/tasknotes/main/media/readme/agenda-dark.png">
        <img alt="Agenda view" src="https://raw.githubusercontent.com/callumalpass/tasknotes/main/media/readme/agenda-light.png">
      </picture>
      <p><b>Agenda</b>. Scheduled and due tasks, listed by day.</p>
    </td>
  </tr>
</table>

There are also mini calendar, Pomodoro and relationships views.

## Task notes

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/callumalpass/tasknotes/main/media/readme/task-note-dark.png">
  <img alt="A task note showing its YAML frontmatter, task card and checklist" src="https://raw.githubusercontent.com/callumalpass/tasknotes/main/media/readme/task-note-light.png">
</picture>

TaskNotes reads and writes the frontmatter. The task card above it can be turned off in settings.

Recurring tasks use RRULE strings with per-instance completion tracking:

```yaml
title: "Weekly review"
recurrence: "DTSTART:20261016;FREQ=WEEKLY;BYDAY=FR"
complete_instances: ["2026-11-06", "2026-11-13"]
```

An individual occurrence can also be given its own note. See [recurring tasks](https://tasknotes.dev/features/recurring-tasks/).

## Natural language input

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/callumalpass/tasknotes/main/media/readme/create-task-dark.png">
  <img alt="Create task dialog parsing a date, tag, context, project, priority and estimate from one line" src="https://raw.githubusercontent.com/callumalpass/tasknotes/main/media/readme/create-task-light.png">
</picture>

The create task dialog parses dates, times, recurrence, `#tags`, `@contexts`, `+projects`, priority, status and time estimates from the text, and highlights the parts it recognised. Checkboxes (`- [ ]`) in notes can also be converted to tasks.

## Other features

- Calendar sync with Google Calendar and Microsoft Outlook, and read-only ICS subscriptions
- Time tracking per task, a Pomodoro timer and session history
- Recurring tasks with fixed or flexible schedules and per-instance completion
- Dependencies between tasks
- Reminders, relative to due or scheduled dates or at a fixed time
- Custom statuses, priorities and fields
- Task link overlays, which show a linked task's status, priority and dates in the editor

## How it works with Bases

TaskNotes registers its view types with Bases: `tasknotesTaskList`, `tasknotesKanban`, `tasknotesCalendar` and `tasknotesMiniCalendar`. Task notes are the rows, and their frontmatter properties are the columns.

The default `.base` files include formulas that can be used for sorting, filtering, grouping or as columns:

```yaml
formulas:
  priorityWeight: if(priority=="none",0,if(priority=="low",1,if(priority=="normal",2,if(priority=="high",3,-1))))
  daysUntilDue: if((due.isEmpty() == false), ((number(date(due)) - number(today())) / 86400000).floor(), null)
  isOverdue: (due.isEmpty() == false) && date(due) < today() && status != "done"
  isRecurring: recurrence && !recurrence.isEmpty()
```

See [default base templates](https://tasknotes.dev/views/default-base-templates/) for the full list.

## Getting started

1. Install **TaskNotes** from **Settings → Community plugins** and enable it. TaskNotes needs Obsidian 1.13.1 or later.
2. Make sure the **Bases** core plugin is enabled under **Settings → Core plugins**.
3. Create a task with **TaskNotes: Create new task**. Open views with **TaskNotes: Open tasks view**, **Open Kanban board**, **Open calendar view** or **Open agenda view**.

For a vault that already has task notes, see [Adopt TaskNotes in an existing vault](https://tasknotes.dev/getting-started/existing-vault/). For upgrading from v4, see the [upgrade guide](https://tasknotes.dev/migration-v4-to-v5/).

## Integrations

TaskNotes has an optional HTTP API, and webhooks can notify other services when tasks change. There is a [browser extension](https://github.com/callumalpass/tasknotes-browser-extension) and a [CLI](https://github.com/callumalpass/tasknotes-cli). See the [HTTP API](https://tasknotes.dev/HTTP_API/), [webhooks](https://tasknotes.dev/webhooks/) and [JavaScript API](https://tasknotes.dev/javascript-api/) docs.

## Language support

Interface: English, German, Spanish, French, Italian, Japanese, Korean, Portuguese, Russian and Chinese.

Natural language parsing: English, German, Spanish, French, Italian, Japanese, Dutch, Portuguese, Russian, Swedish, Ukrainian and Chinese.

## License

MIT. See [LICENSE](LICENSE).
