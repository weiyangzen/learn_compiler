# Research: sources/rust/library/std/src/sys/sync/mutex/fuchsia.rs

## Purpose
`mutex/fuchsia.rs` implements a priority-inheriting mutex for Fuchsia using Zircon futex operations. It stores the owning thread handle in the futex word so the kernel can boost the owner while other threads wait.

## Important APIs/Data Structures
- `Mutex { futex: Atomic<u32> }`.
- `UNLOCKED` and `CONTESTED_BIT` encode lock state in a `zx_handle_t`-sized word.
- Helpers `to_state`, `to_owner`, `is_contested`, and `mark_contested` manage owner/contended encoding.
- Public methods: `new()`, `try_lock()`, `lock()`, and unsafe `unlock()`.
- `lock_contested()` waits with `zx_futex_wait`; `wake()` calls `zx_futex_wake_single_owner`.

## Control Flow
Fast-path locking CASes `UNLOCKED` to the current thread handle. On contention, the slow path marks the state contested, waits on the futex with the previous owner, then retries acquisition using a contested-owned state. Unlock swaps to `UNLOCKED`; if the old state was contested, it wakes a single owner-aware waiter.

## Dependencies
- Fuchsia Zircon constants and calls from `crate::sys::fuchsia`.
- Atomic acquire/release ordering for lock ownership.

## Integration Points
- Selected by `mutex/mod.rs` for `target_os = "fuchsia"`.
- Paired with futex-backed condvars/rwlocks on Fuchsia through `sys/sync`.
- Provides the primitive behind higher-level `std::sync::Mutex`.

## Risks
- Reentrant locking or owner exit before unlock can make Zircon report invalid owner state and this implementation panics.
- Handle reuse can boost an unrelated thread if a mutex owner exits without unlocking; the file documents that this cannot currently be prevented.
- Encoding relies on low bits of `zx_handle_t` handles.

## Test/Build Signals
- Fuchsia builds should cover uncontended, contended, try-lock, and wake-after-unlock paths.
- Stress tests should include owner priority inheritance and reentrant-lock failure behavior.
