---
id: 24801f88-b5b4-42ba-b368-005eabad6ecc
title: ot task create overwrites an existing WorkItem with the same folder name
type: bug
status: triage
size: small
created_at: 2026-12-29T13:23:02.063094+00:00
author:
  name: Tom Hicks
  email: headhunter3@gmail.com
tags:
  - bug
---

# ot task create overwrites an existing WorkItem with the same folder name

## Problem Summary

`ot task create` silently replaces an existing WorkItem when the new title produces the same folder name. The first task's file is lost, the command prints "Created WorkItem" and exits 0, and `ot check` does not notice.

`sanitize_folder_name` (in `src/ot/cli.py`) builds the folder name from only the first 6 alphanumeric words of the title. `cmd_task_create` then passes `<folder>/index.md` to `write_work_item`, which replaces whatever is there with `os.replace`. Nothing checks whether the folder is already in use.

Unrelated tasks can clash in several ways:

- **Long titles** that share their first 6 words.
- **Identical titles**, or titles that differ only in punctuation or capitalization.
- **Titles with no ASCII letters or digits**, such as `修正` and `追加`, which all become `Task`.
- **Subtasks** of the same parent, in the same ways.

If the replaced task has subtasks, they stay in the folder with a `parent` that no longer exists. `ot check` reports that only as a broken parent reference. Any attachments in the folder would then sit under the new task.

Found with 0.5.0 while creating 56 tasks in another project, where 2 were lost. Also reproduced with the source at `0965ef8`.

## Steps to Reproduce

1. Run `./oat task create --no-edit -m "Add a wide layout for editing saving throws"`.
2. Run `./oat task create --no-edit -m "Add a wide layout for editing skills"`.
3. Both commands report success with the same path, `.ot/tasks/AddAWideLayoutForEditing/index.md`.
4. `./oat task list` shows only the second task.

## Expected Behavior

Creating a WorkItem never modifies or replaces an existing one. Both tasks exist afterwards, each in its own folder.

Suggested fix: when the folder already exists, add the new item's short ID, for example `AddAWideLayoutForEditing-fbe15a`. `cmd_meeting_start` already does this for meeting folders. The target path is worked out in two places in `cmd_task_create` (before the editor opens, and again when the title comes from the editor), so both need it.

## Acceptance Criteria

- [ ] Creating a task whose folder name is taken leaves the existing `index.md` unchanged and writes the new task to a different folder.
- [ ] The same holds for subtasks of one parent, for identical titles, and for titles with no ASCII letters or digits.
- [ ] The same holds when the title is entered in the editor.
- [ ] Folder names are unchanged when there is no clash.
- [ ] Regression tests cover each case above.
- [ ] ADR-0026 amendment describing how clashes are handled, and a CHANGELOG entry.
