# Research: sources/rust/library/std/src/sys/sync/thread_parking/unsupported.rs

## Purpose
`thread_parking/unsupported.rs` is the no-op parker fallback for targets without blocking thread support. It preserves the internal `Parker` API shape while making park and unpark inert.

## Important APIs/Data Structures
- `pub struct Parker {}` is zero-sized.
- Methods `new_in_place`, unsafe `park`, unsafe `park_timeout`, and `unpark` are no-ops.

## Control Flow
All operations return immediately. There is no state and no blocking.

## Dependencies
- `Pin` and `Duration` only for signature compatibility.

## Integration Points
- Selected by `thread_parking/mod.rs` fallback cfg arm.
- Used on targets where thread parking cannot be supported.

## Risks
- If selected on a threaded target, synchronization using park/unpark would spin or proceed incorrectly.
- Timeouts do not actually wait, which is only acceptable for unsupported/no-thread environments.

## Test/Build Signals
- Unsupported-target builds should compile without OS blocking APIs.
- Tests should assert operations return immediately when this backend is intentionally selected.
