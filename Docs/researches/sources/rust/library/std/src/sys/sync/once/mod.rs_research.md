# Research: sources/rust/library/std/src/sys/sync/once/mod.rs

## Purpose
`once/mod.rs` selects Rust `std`'s platform implementation of one-time initialization. It prefers custom futex or queue algorithms over OS `pthread_once`/`InitOnceExecuteOnce` to support Rust-specific arguments, poisoning, and optimized fast paths.

## Important APIs/Data Structures
- `cfg_select!` chooses `futex`, `queue`, or `no_threads`.
- Re-exports `Once` and `OnceState` from the selected module.
- The file-level comment explains why `std` implements once internally.

## Control Flow
Only compile-time selection happens here. Futex-capable targets use `once/futex.rs`; targets with threads but without the futex backend use `once/queue.rs`; fallback targets use `once/no_threads.rs`.

## Dependencies
- Sibling once backend files.
- Target cfgs for OS, vendor, family, and atomic feature availability.

## Integration Points
- Re-exported by `sys/sync/mod.rs`.
- Supports higher-level public synchronization primitives needing one-time initialization.

## Risks
- Incorrect backend selection can choose a waiting primitive unavailable for the target.
- All backends must expose equivalent poisoning and state-management APIs.

## Test/Build Signals
- Cross-target builds should exercise futex, queue, and no-thread arms.
- Public `Once` tests should pass unchanged across all selected backends.
