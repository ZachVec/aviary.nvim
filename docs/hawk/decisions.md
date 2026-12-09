# Hawk decisions

See the [architecture](./architecture.md) and the interface contracts in
[Hawk and Tab](../../lua/aviary/hawk/init.lua).

## One worktree per tab

A Tab fixes its worktree when opened. Independent instances let users keep
multiple comparisons side by side and keep revision choices associated with the
worktree that interprets them.

## Separate draft input from the displayed comparison

Metadata rows hold drafts. A successful Git query updates the comparison and
its title, so users can correct an invalid draft while seeing the last successful
result.

## Direct and merge-base share one Snapshot

Both styles use the same endpoint draft rows and produce the same change and
preview data. Keeping the style as a draft lets users change the baseline rule
with the same edit and refresh workflow as changing an endpoint.

## Construction and closure have separate scopes

Synchronous construction acquires the full layout and rolls it back on failure.
Normal closure ends Lua state immediately and defers native reclamation so the
initiating window or buffer operation can finish. The rollback transaction may
restore focus, so its lifetime ends with construction.

## The UI owns query flows

List and preview queries borrow the context of their respective Tab-owned
flows. Separate cancellation lets users refresh the list while continuing to
inspect the represented versions.

## Capture file versions at comparison time

A change row keeps the blob IDs captured by the comparison. Preview continues
to show the selected versions when Git refs or the index change.

## Read marks follow the captured change

A refresh rebuilds change rows, so read marks are matched by the captured paths,
status, kind and blob IDs rather than by list position. Unchanged entries keep
their mark; changed or new entries start unread. Resetting every refresh would
lose review progress, while matching only by path would mark unreviewed content
as read. Mode changes are not part of the identity because the list does not
display them.
