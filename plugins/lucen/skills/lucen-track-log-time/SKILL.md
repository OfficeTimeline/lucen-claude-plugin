---
name: lucen-track-log-time
description: >
  This skill should be used whenever the user wants to log time after the fact
  in Lucen Track — phrases like "log 2h on X", "I worked 90 minutes on the
  billing refactor yesterday", "track an hour against PROJ-123", "add a time
  entry for Monday". Use this skill for backfilling entries; use lucen-track-timer
  for real-time tracking instead.
metadata:
  version: "0.1.0"
---

# Log time in Lucen Track

Use this skill to write a new time entry against a project (and optional phase,
todo, and tags). For real-time tracking, use the `lucen-track-timer` skill instead.

## Workflow

1. **Resolve the project + phase.**
   - If the user mentioned a ticket / issue / branch identifier (e.g.
     `PROJ-123`, `feature/login-bug`, a Linear or Jira key), call `track_search-todos`
     with that reference. A match returns the project and phase, so skip the
     next step.
   - Otherwise call `track_get-projects` and pick the project + phase that matches
     the user's description. If multiple plausible matches exist, ask the user
     which one to use before writing.

2. **Resolve any tags.** If the user mentioned a tag (e.g. "tag it as #review",
   "billable"), call `track_search-tags` to resolve each tag name to a tag id.

3. **Write the entry.** Call `track_create-time-entry` with the resolved project,
   phase, optional todo, optional tag ids, date, duration, and any note the
   user provided.

## Rules

- Never fabricate project, phase, todo, or tag IDs. Always resolve via
  `track_search-todos`, `track_get-projects`, or `track_search-tags` first.
- If the user is vague about which project ("log an hour on the website
  thing"), list candidates from `track_get-projects` and ask before writing.
- Durations are in minutes unless the tool documents otherwise. If the user
  says something ambiguous like "a couple of hours," confirm before writing.
- If a tool says the Lucen account isn't linked to a Lucen Track user, pass
  that on: the user signs in to Lucen Track once with their Lucen account. For
  any other sign-in error, tell the user to reconnect Lucen. Do not retry
  repeatedly.

## Do not

- Do not call `track_start-timer` from this skill. If the user actually wants a
  running timer, ask them to use the `lucen-track-timer` skill instead.
- Do not duplicate an existing entry. If the user is correcting an entry they
  already created, route them to the `lucen-track-fix-entry` skill.
