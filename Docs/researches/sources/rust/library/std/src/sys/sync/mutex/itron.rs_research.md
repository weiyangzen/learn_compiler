# Research: sources/rust/library/std/src/sys/sync/mutex/itron.rs

## Purpose
`mutex/itron.rs` implements a SOLID/ITRON mutex backend around ITRON mutex objects. It lazily creates an OS mutex ID and destroys it when the Rust mutex is dropped.

## Important APIs/Data Structures
- `Mutex { mtx: SpinIdOnceCell }` stores a lazily initialized ITRON mutex ID.
- `new_mtx()` calls `abi::acre_mtx` with a `T_CMTX` configuration.
- `lock()` calls `loc_mtx`, unsafe `unlock()` calls `unl_mtx`, and `try_lock()` calls `ploc_mtx`.
- `Drop` deletes the OS mutex with `del_mtx` if initialized.

## Control Flow
The first lock-like operation initializes the mutex ID through `SpinIdOnceCell`. Locking delegates to ITRON and aborts on unexpected errors. Try-lock reports false for timeout/unavailable behavior and true on success. Drop deletes the created ITRON object.

## Dependencies
- `crate::sys::pal::itron::{abi, error, spin::SpinIdOnceCell}`.
- ITRON error helpers `expect_success`, `expect_success_aborting`, and `fail`.

## Integration Points
- Selected by `mutex/mod.rs` for `target_os = "solid_asp3"`.
- Used by the ITRON condvar implementation for explicit unlock/relock.

## Risks
- Lazy OS-object creation can fail and is surfaced through the ITRON error path.
- Dropping while locked or while waiters exist depends on OS behavior and higher-level guarantees.
- Error handling aborts on some failures because lock ownership state cannot be safely recovered.

## Test/Build Signals
- SOLID/ITRON builds should validate OS mutex creation/deletion and try-lock error mapping.
- Concurrency tests should cover condvar wait using this mutex.
