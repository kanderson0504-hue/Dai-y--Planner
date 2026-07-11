# Daily Planner — Spec (v1)

## Vision

A single page, in your browser, that shows today — and only today. Open it,
see what you meant to do today, check things off as you do them, and see at
a glance what's still left. No accounts, no projects, no future planning.
Just today.

## Who it helps

One person, planning their own day. Not a team tool, not a project manager.
Someone who wants a fast list to dump today's tasks into and tick through —
nothing to configure, nothing to learn.

## What v1 does

- Add a task to today's list (a short text description).
- See all of today's tasks in a list.
- Check a task off as done.
- Uncheck it if you checked it by mistake.
- See what's left to do (remaining/incomplete tasks are visibly distinct
  from completed ones — e.g. still in the list, struck through or moved
  down, not hidden).
- Delete a task that no longer belongs on the list.
- Tasks persist across a page reload (so closing the tab doesn't lose
  today's list), for the same day.

That's the whole app: list, check off, see what's left.

## What we are not building yet

- User accounts, login, or multi-user support.
- Syncing across devices or browsers.
- Multiple lists, projects, tags, or categories.
- Due dates, times, reminders, or notifications.
- Recurring tasks.
- Planning for days other than today (no calendar, no "tomorrow" view,
  no history/archive of past days).
- Drag-and-drop reordering, priorities, or sorting options.
- Editing a task's text after creation (delete and re-add instead, for now).
- A backend/server or database — v1 is a static, client-only page.
- Mobile app, browser extension, or offline-install (PWA) packaging.

## How we'll check that it works

Manual acceptance walkthrough, done in a real browser:

1. Open the app with no prior data — the list is empty and the empty state
   is clear (not just a blank screen).
2. Add three tasks — all three appear in the list, in the order added.
3. Check one off — it's visibly marked done, and the "what's left" count/view
   reflects two remaining.
4. Uncheck it — it returns to the incomplete state and the count goes back
   to three remaining.
5. Delete a task — it disappears and doesn't come back on reload.
6. Reload the page — the remaining tasks and their checked/unchecked state
   are exactly as left before reload.
7. Add a task with empty/whitespace-only text — it's rejected, not added
   as a blank item.

Once these pass by hand, we'll back them with automated tests (unit tests
for the task list logic, a couple of end-to-end tests for the flows above)
before extending past v1.<img width="976" height="543" alt="Screenshot 2026-07-11 at 4 24 03 PM" src="https://github.com/user-attachments/assets/c5f0b37f-f27c-481f-b05a-41820f6e85a3" />
