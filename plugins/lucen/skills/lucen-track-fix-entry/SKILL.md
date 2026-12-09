---
name: lucen-track-fix-entry
description: >
  This skill should be used whenever the user wants to correct an existing
  Lucen Track time entry — phrases like "fix yesterday's entry", "change the
  duration of my Monday entry", "move it to a different project", "detach the
  todo from that entry", "remove the #billable tag", "I logged the wrong
  project". Use this skill for updates; use lucen-track-log-time to create a new entry.
metadata:
  version: "0.1.0"
---

# Fix an existing Lucen Track entry

Use this skill to update fields on a time entry that's already been written.
Never delete-and-recreate to fix a mistake — `track_update-time-entry` is the right
tool.

## Workflow

1. **Find the entry.** Call `track_get-time-entries` for the date or user the
   correction applies to. If multiple entries match the user's description
   ("yesterday's 2h entry" when there are two 2h entries), ask which one
   before changing anything.

2. **Resolve any new references.**
   - New project / phase / todo: use `track_search-todos` first if there's a ticket
     reference, otherwise `track_get-projects`.
   - New tags: use `track_search-tags` to resolve tag names to ids.

3. **Update with only the fields that change.** Call `track_update-time-entry` with
   the `entry_id` and ONLY the fields the user is changing. Do not re-send
   unchanged fields — that risks overwriting values the user didn't intend to
   touch.

   To detach a todo or remove tags, pass an explicit null or empty value for
   that field.

## Rules

- Never fabricate project, phase, todo, entry, or tag IDs. Always look them
  up first.
- If the user describes the entry ambiguously, list candidates from
  `track_get-time-entries` and ask before updating.
- Durations are in minutes unless the tool documents otherwise. Confirm
  ambiguous phrases like "a bit shorter" before writing.
- Send only the changed fields. Do not re-send the full entry.
- If a tool says the Lucen account isn't linked to a Lucen Track user, pass
  that on: the user signs in to Lucen Track once with their Lucen account. For
  any other sign-in error, tell the user to reconnect Lucen. Do not retry
  repeatedly.

## Do not

- Do not call `track_create-time-entry` to "fix" an entry by replacement. That
  creates a duplicate. Use `track_update-time-entry`.
- Do not modify the timer from this skill — route timer changes to
  the `lucen-track-timer` skill.
