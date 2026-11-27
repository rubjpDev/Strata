# Issue tracker: Linear

Issues and specs for this repo live in the Linear workspace `Strata` (`https://linear.app/open-strata`), team `Strata` (`STR`; team ID `8a3d94a1-b10f-444d-ae87-94de7eb70605`). Use the Linear MCP tools for all operations. If Linear MCP is unavailable, ask the user to connect it; do not fall back to GitHub Issues.

## Conventions

- **Create an issue**: `save_issue` with `team: "Strata"`, `title`, and `description`. Omit `project` unless the user names one.
- **Read an issue**: `get_issue` with its identifier (e.g. `STR-123`); read comments with `list_comments` using `issueId`.
- **List issues**: `list_issues` with `team: "Strata"` plus `label`, `state`, `assignee`, or `parentId` filters.
- **Comment on an issue**: `save_comment` with `issueId` and `body`.
- **Apply / remove labels**: `save_issue` with `addLabels` / `removeLabels`. Use `labels` only when intentionally replacing the full label set.
- **Change status**: `save_issue` with `state`. Use `Done` for completed work, `Canceled` for rejected/wontfix work, and `Duplicate` with `duplicateOf` for duplicates.
- **Close**: post the explanation with `save_comment`, then set the appropriate terminal state.
- **Make an issue a sub-issue of a parent**: set `parentId` on the child.
- **Blocking**: use Linear's native relations: `blockedBy` for issues blocking this one and `blocks` for the inverse. Remove edges with `removeBlockedBy` / `removeBlocks`. A ticket is unblocked when every blocker has status type `completed`, `canceled`, or `duplicate`.
- **Claim**: `save_issue` with `assignee: "me"`.

Linear statuses represent execution state (`Backlog`, `Todo`, `In Progress`, `In Review`, `Done`, `Canceled`, `Duplicate`). Triage labels represent triage state; see `triage-labels.md`. Existing `Bug`, `Improvement`, and `Feature` labels are categorisation labels.

## Pull requests as a triage surface

**PRs as a request surface: no.** GitHub pull requests are not part of the triage queue unless the user changes this file.

## When a skill says "publish to the issue tracker"

Create a Linear issue in team `Strata`.

## When a skill says "fetch the relevant ticket"

Read it with `get_issue` and `list_comments` as above.

## Wayfinding operations

Used by `/wayfinder`. The **map** is a single Linear issue labelled `wayfinder:map`, with child issues as tickets.

- **Map**: a Linear issue labelled `wayfinder:map`, holding the Notes / Decisions-so-far / Fog body.
- **Child ticket**: a Linear issue whose `parentId` is the map, labelled `wayfinder:<type>` (`research`/`prototype`/`grilling`/`task`). Create tickets in intended frontier order.
- **Blocking**: use native `blockedBy` relations.
- **Frontier query**: `list_issues` with `team: "Strata"` and `parentId` set to the map. Inspect candidates with `get_issue`, dropping closed tickets, tickets with an active blocker, and tickets with an assignee. Sort the rest by `createdAt`, oldest first; the first wins.
- **Claim**: set `assignee: "me"` as the session's first write.
- **Resolve**: `save_comment` with the answer, set `state: "Done"`, then append a context pointer (gist + link) to the map's Decisions-so-far.
