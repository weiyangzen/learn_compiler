# Research: sources/newlib-cygwin/winsup/cygwin/sync.cc

## Purpose

This file implements Cygwin's internal `muto` synchronization primitive. A `muto` behaves like a recursive mutex optimized to avoid kernel calls on the uncontended path, while still falling back to a Windows event object when a thread must block.

It also defines `lock_process::locker`, a global no-copy `muto` used by process-wide locking helpers elsewhere in the runtime.

## Important APIs and Data Structures

- `muto::init(const char *s)` initializes the lock name, waiter counter, and fallback auto-reset event.
- `muto::grab()` marks the current TLS object as owning the lock.
- `muto::acquire(DWORD ms)` acquires the lock, allowing recursive visits by the owning thread and optionally timing out through `WaitForSingleObject`.
- `muto::acquired()` reports whether the current thread owns the lock.
- `muto::release(_cygtls *this_tls)` releases one recursive visit and wakes one waiter when the visit count reaches zero.
- Internal fields used here include `name`, `tls`, `visits`, `waiters`, `sync`, and `bruteforce`.
- `_my_tls` provides thread identity for ownership checks.

## Control Flow

Initialization uses `InterlockedExchangePointer` to make the first caller create the fallback event while later racing callers yield until `bruteforce` is visible. `waiters` starts at `-1`, so the owning thread's pending waiter accounting is balanced when the last recursive visit is released.

Acquisition first compares the current TLS pointer with `tls`. If the thread already owns the lock, it only increments `visits`. Otherwise it increments `waiters` for blocking acquisitions, spins through an interlocked exchange on `sync`, and waits on `bruteforce` when another owner is active. Once acquired, it records the owner TLS and increments the recursive visit count.

Release verifies ownership and a nonzero visit count. The final release clears `tls`, resets `sync`, decrements `waiters`, and signals the event if waiters may exist. A special name beginning with `!` closes the fallback event when no waiters remain, supporting one-shot locks that will not be reused.

## Dependencies

- Windows synchronization APIs: `CreateEvent`, `WaitForSingleObject`, `SetEvent`, `CloseHandle`.
- Windows interlocked operations: `InterlockedExchangePointer`, `InterlockedIncrement`, `InterlockedExchange`, `InterlockedDecrement`.
- Cygwin TLS and diagnostics from `cygtls.h`, `thread.h`, `miscfuncs.h`, and `winsup.h`.
- `api_fatal`, `yield`, `SetLastError`, and `ERROR_NOT_OWNER` for failure handling and diagnostics.

## Integration Points

`muto` is a low-level runtime primitive used by shared Cygwin components that need cheap process-local locking. This file is directly integrated with TLS ownership tracking rather than pthread mutex abstractions, so callers must follow the acquire/release pairing contract and pass the correct TLS pointer on release.

`lock_process::locker` provides a process-wide lock object used by code that needs a broad critical section, such as process/file descriptor manipulation in other Cygwin runtime files.

## Risks

- The implementation depends on precise waiter accounting. Incorrect nonzero timeout usage or unbalanced release calls can leave waiters unsignaled or signal unnecessarily.
- `muto::init` is intentionally lock-free but relies on waiting for `bruteforce` publication after a racing initializer wins the name exchange.
- Recursive ownership is keyed by the address of `_my_tls`; any misuse across threads fails with `ERROR_NOT_OWNER`.
- The disabled destructor notes race concerns and the active implementation assumes `muto` instances generally live until process exit, except for the special one-shot `!` case.

## Test and Build Signals

Relevant validation would include multi-threaded acquire/release stress, recursive acquisition, timed acquisition failure, wrong-owner release, and contention with many waiters. Build signals are Cygwin runtime compilation against Windows synchronization declarations and successful linkage of `muto` methods used by other runtime objects.
