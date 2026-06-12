# Research: sources/rust/src/tools/miri/src/borrow_tracker/tree_borrows/perms.rs

## Purpose

`perms.rs` defines the Tree Borrows permission state machine. It controls how a tag's permission changes under local or foreign reads and writes, how protectors affect transitions, which transitions are diagnostic-relevant, and which summaries are safe for traversal optimizations.

## Important APIs/data structures

- Private `PermissionPriv` states are `Cell`, `ReservedFrz { conflicted }`, `ReservedIM`, `Unique`, `Frozen`, and `Disabled`.
- Public `Permission` wraps `PermissionPriv` to hide direct construction.
- `PermTransition` records `from` and `to` states for history and diagnostics.
- Constructors include `new_unique`, `new_reserved_frz`, `new_reserved_im`, `new_frozen`, `new_disabled`, and `new_cell`.
- `Permission::perform_access()` dispatches through child/foreign read/write transition functions.
- `associated_access()` chooses the implicit access caused by a reborrow or protector release.
- `can_be_replaced_by_child()` supports safe tree compaction during provenance GC.
- `strongest_idempotent_foreign_access()` and `strongest_allowed_local_access()` feed traversal and wildcard optimizations.
- Diagnostics implementations provide display names, short names, summaries, relevance filtering, and transition endpoints.

## Control flow

Local child reads are allowed except on `Disabled`. Local child writes activate reserved states into `Unique`, keep `Unique`, and reject `Frozen` or `Disabled`; protected conflicted reserved states reject writes. Foreign reads may freeze or disable writable states, and protected reserved states become conflicted. Foreign writes disable most states except `Cell` and unprotected `ReservedIM`. `Permission::perform_access` returns `None` when a child access is forbidden, otherwise it returns a `PermTransition` that callers apply to the location state.

## Dependencies

The file depends on `AccessKind`, Tree Borrows `AccessRelatedness`, diagnostics `TransitionError`, `IdempotentForeignAccess`, and wildcard access levels. Its test module depends on `exhaustive.rs`.

## Integration points

`tree.rs` calls this state machine for every per-location per-node access and interprets `None` or protected disablement as UB. `diagnostics.rs` uses transition displays, summaries, endpoints, and relevance filtering for error history. `foreign_access_skipping.rs` relies on permission-derived SIFA values. GC code in `tree.rs` relies on `can_be_replaced_by_child` before replacing a dead parent by its only child.

## Risks

The state machine embodies Tree Borrows soundness. Protected `ReservedFrz` conflict handling is particularly subtle because it models `noalias` ordering. `Cell` and `ReservedIM` deliberately survive more foreign writes, so mixing them with protectors would be unsound and is guarded by tests and assertions. Partial ordering and transition relevance assume monotonic movement through the state graph; changing transitions requires updating diagnostics and GC replacement logic.

## Test/build signals

Signals include exhaustive tests for idempotence, foreign-read-after-foreign-write, SIFA correctness, partial-order reachability, and strongest local access. Runtime Tree Borrows pass/fail suites should cover protected `noalias`, two-phase activation, interior mutability, disabled/frozen access failures, wildcard precision, and provenance GC compaction.
