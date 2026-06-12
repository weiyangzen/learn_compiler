# Research: sources/rust/library/std/src/sys/sync/thread_parking/windows7.rs

## Purpose
`thread_parking/windows7.rs` implements parking for Windows 7 using keyed events. It avoids newer wait-on-address APIs while preserving Rust's one-token park/unpark semantics.

## Important APIs/Data Structures
- `Parker { state: AtomicI8 }`.
- States: `PARKED`, `EMPTY`, and `NOTIFIED`.
- Public methods: `new_in_place`, unsafe `park`, unsafe `park_timeout`, and `unpark`.
- `keyed_events` submodule calls `NtWaitForKeyedEvent` and `NtReleaseKeyedEvent`.

## Control Flow
The parker consumes an existing notification or marks itself parked and waits on a keyed event keyed by the parker address. `unpark` swaps in `NOTIFIED` and releases the keyed event if a thread was parked. Timeout handling waits with a relative timeout and fixes state after return, preserving racing notifications.

## Dependencies
- Windows NT keyed-event system calls through `crate::sys::c`/PAL bindings.
- Atomic state transitions and `Pin<&Self>`.

## Integration Points
- Selected by `thread_parking/mod.rs` for `target_vendor = "win7"`.
- Supports public thread parking on Windows 7 where newer primitives are unavailable.

## Risks
- Keyed events are low-level NT APIs; error handling and timeout conversion must be exact.
- Address-keyed waiting requires the parker object to remain pinned.
- Races between timeout and unpark must not leave stale keyed-event releases.

## Test/Build Signals
- Windows 7 tests should cover unpark-before-park, contended park, and timed park.
- Platform CI should verify keyed-event symbols and behavior.
