# 2. QueueSelectionService is the single source of truth for the selected queue

- **Status:** Accepted
- **Date decided:** 2025-05-12 for the service; 2026-07-23 for the deep-link rule
- **Date recorded:** 2026-12-24

## Context

The message list, the queue dropdown and a deep-linked route all need to agree on "which
queue am I looking at". The list also restores the signed-in user's last-used queue from
the backend when nothing is selected yet.

If the list fetched a route queue itself, the dropdown would not see the selection, and
`restoreLastUsedQueue()` could overwrite the route with the stored preference. That is
what happened: fetching `:queueName` directly let the restored preference win and showed
the wrong queue's messages (found 2026-07-23).

## Decision

`QueueSelectionService` holds a `BehaviorSubject<string | null>` and is the only writer
the list listens to.

- `QueueDropdownComponent` and a deep-linked `/messages/:queueName` route both call
  `setSelectedQueue`.
- `MessageListComponent` subscribes to `selectedQueue$` and refetches on every emission.
- A deep-linked queue is **published** into the service, not fetched by the list. The
  dropdown then displays it, and the last-used restore sees a selection already exists
  and stands down.

`MessageListComponent` mounts `<app-queue-dropdown>`, which is what gives the service a
writer on the main screen.

## Consequences

- Changing the selected queue anywhere drives the message list. New screens that care
  about the current queue read this service rather than inventing a second copy.
- `/messages/:queueName` is also the return target from the detail view (Back, and after
  a delete or move-to-DLQ). Without that route those navigations fail with NG04002.
- The list still accepts a queue typed into its text box; that path writes the same
  service.

## Alternatives considered

- **Each component keeps its own selected queue.** Rejected: the dropdown, the route and
  the last-used restore would drift, which is the bug this rule closed.
- **The list fetches the route queue directly.** Rejected: the dropdown would not update,
  and the restored preference could silently replace the deep link.
