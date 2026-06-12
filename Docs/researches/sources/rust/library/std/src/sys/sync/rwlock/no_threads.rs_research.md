# Research: sources/rust/library/std/src/sys/sync/rwlock/no_threads.rs

## Purpose
`rwlock/no_threads.rs` implements a reader-writer lock fallback for targets without threading. It tracks local read/write state to catch invalid recursive or conflicting usage.

## Important APIs/Data Structures
- `RwLock { mode: Cell<isize> }`.
- `0` means unlocked, positive values count readers, and `-1` means writer locked.
- Public methods: `read`, `try_read`, `write`, `try_write`, unsafe `read_unlock`, unsafe `write_unlock`, and unsafe `downgrade`.

## Control Flow
Read locking increments the counter if no writer is active. Write locking asserts the mode is zero and sets `-1`. Unlock methods decrement or reset the mode. Downgrade changes writer mode to one reader.

## Dependencies
- `crate::cell::Cell`.

## Integration Points
- Selected by `rwlock/mod.rs` for fallback no-thread targets.
- Supports the same internal API as threaded rwlock backends.

## Risks
- Unsound if selected on a target with actual concurrent threads.
- Counter overflow is not a practical no-thread issue but would be dangerous if misused in threaded contexts.
- Recursive write/read conflicts panic or return false instead of blocking.

## Test/Build Signals
- No-thread tests should cover read counts, write exclusion, try methods, and downgrade.
- Builds should not reference OS synchronization functions.
