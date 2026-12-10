# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this folder is

- `index.html` is the whole app: markup, CSS and JS in one file, no dependencies.
- `Weekly-OS-fix-plan.md` is a change plan for a separate Claude artifact called "Weekly OS" (slug `3a91966f-a62e-4f21-8100-8b37764f4ca4`). It is not code in this folder. Its steps use `edit_version` and `db_*` tools, and the backup file it names (`Weekly-OS-open-reflections-backup.json`) does not exist here.
- This folder is a git repository (branch `main`). `.gitignore` excludes OS/editor files and `.claude/settings.local.json`.

## Commands

- There is no build, lint, package manager or test suite. Do not look for one.
- Run the app by opening `index.html` in a browser, for example `start index.html` in PowerShell.
- Testing is manual: add a task, toggle complete, use "Hide completed", delete (confirm dialog), and reload to check persistence.

## Architecture (`index.html`)

- The `<script>` block is organised in order: storage, business logic (`compareTasks`, `isOverdue`, `validate`), actions (`addTask`, `toggleTask`, `deleteTask`), rendering (`render`), then events. The module-level `tasks` array is the single source of truth.
- Persistence is `localStorage` under the key `todo-app-tasks-v1`, holding a JSON array of `{id, task, dateline, owner, priority, done, project, completedAt}`. `project` is the optional folder name ("" when none). `completedAt` is an ISO string set when a task is ticked and `null` when unticked. Tasks saved before these two fields existed have neither, so always read them defensively (`task.project || ""`). Adding optional fields like this needs no migration; removing or renaming a field does.
- Reminder bookkeeping lives under a separate key, `todo-app-reminders-v1`: a map of task id to the `YYYY-MM-DD` day it was last notified. It keeps each overdue task to one browser notification per day.
- Mutators update `tasks` and call `saveTasks()`. `toggleTask` and `deleteTask` also call `render()`. `addTask` does not; the submit handler calls `render()`. Any new mutator must call `render()` itself.
- Sorting happens at render time through `compareTasks`: open tasks before done, High before Medium before Low, then earliest dateline. The `tasks` array itself is never reordered.
- `render()` rebuilds the whole list on every call. It uses `createElement` and `textContent`, not `innerHTML`, because task and owner text is user input. Keep that rule for any new rendering code.
- Overdue means the dateline is before local midnight and the task is not done. Dates are parsed as `YYYY-MM-DDT00:00:00` so they are read as local time.
- Theme colours are CSS custom properties on `:root`. The dark palette is defined twice: under `prefers-color-scheme: dark` and under `:root[data-theme="dark"]`. Keep the two blocks identical when you change a colour. The Theme select (System/Light/Dark) sets `data-theme` on `<html>` to `light` or `dark`; System removes it so the OS setting applies. The choice is stored under `todo-app-theme-v1`.
- High-priority open tasks are tinted red with `color-mix` against `--high`, so they follow the theme without extra palette entries. Completed tasks keep the normal look.
- Open tasks have a "Folder" button that opens an inline editor. It only changes `project`, and completed tasks cannot be edited.
- The "Hide completed" checkbox and the folder filter are UI state only and are not saved.
- Reminders: `checkReminders()` runs at the end of every `render()` and once a minute from a `setInterval`. It shows the overdue banner and fires `Notification`s when permission is granted. The "Enable reminders" button only appears while permission is `default`.

## Gotchas

- Storage calls are wrapped in `try/catch`. If saving fails, `#error` shows a message but the in-memory list keeps working until reload.
- The `priority` dropdown defaults to Medium, and the form resets to that default after each add.
