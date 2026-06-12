# Research: sources/rust/library/std/src/sys/sync/thread_parking/mod.rs

## Purpose
`thread_parking/mod.rs` selects the platform implementation of `Parker`, the low-level primitive backing `std::thread::park` and `Thread::unpark`.

## Important APIs/Data Structures
- `cfg_select!` chooses `futex`, `id`, `windows7`, `darwin`, `xous`, `pthread`, or `unsupported`.
- Re-exports `pub use <backend>::Parker`.

## Control Flow
Selection is compile-time only. Futex-capable targets use the futex parker; special platforms use thread-ID, Windows keyed events, libdispatch, Xous ticktimer, pthread condvars, or a no-op unsupported fallback.

## Dependencies
- Sibling `thread_parking` backend files.
- Target cfg predicates and target feature `atomics`.

## Integration Points
- Re-exported by `sys/sync/mod.rs`.
- Queue-based once/rwlock code and public thread parking depend on this selection.

## Risks
- Choosing `unsupported` for a target with public thread parking expectations would make parks no-ops.
- Backend behavior must preserve the single-token `park/unpark` contract across all platforms.

## Test/Build Signals
- Cross-target builds should cover each cfg arm.
- Public thread parking tests should be run on representative futex, pthread, Darwin, Windows 7, Xous, and ID-based targets.
