# Research: sources/rust/library/std/src/sys/pal/sgx/waitqueue/mod.rs

## Purpose
This file implements an enclave-side wait queue used by SGX synchronization primitives. It records wake state inside the enclave so untrusted userspace event delivery can be treated as potentially spurious.

## Important APIs and Data Structures
`WaitEntry` stores a waiting thread's `Tcs` and `wake` flag. `WaitVariable<T>` combines a `WaitQueue` with protected data. `NotifiedTcs` records whether a guard will wake one thread or all threads. `WaitGuard` is an RAII guard that unlocks the spin mutex and sends wake events on drop. `WaitQueue` owns an `UnsafeList<SpinMutex<WaitEntry>>`.

## Control Flow
`wait` pushes a stack-allocated entry into the queue, drops the caller's guard, runs `before_wait`, and waits on `EV_UNPARK` until the entry's wake flag is set. `wait_timeout` similarly registers an entry, waits with timeout filtering, reacquires the queue lock, and removes its entry if no notifier set `wake`. `notify_one` pops one entry, sets its wake flag, and returns a guard that sends to that TCS on drop. `notify_all` drains the list, marks every entry awake, and later sends a broadcast event.

## Dependencies
The module depends on `fortanix_sgx_abi`, SGX `thread` and `usercalls`, local `SpinMutex`, local `UnsafeList`, panic catching, `NonZero`, and `Duration`.

## Integration Points
It underpins SGX mutex and condition-variable implementations elsewhere in the standard library. It is exported through `sgx::waitqueue`.

## Risks
The safety model depends on stack-allocated list entries remaining alive until removed or notified. Panics in `before_wait` abort to avoid unwinding over registered stack nodes. Lock ordering in `wait_timeout` is critical to avoid deadlock with concurrent notifiers.

## Test and Build Signals
The file includes `#[cfg(test)] mod tests`; its direct queue smoke test lives in `waitqueue/tests.rs`. Broader confidence requires SGX synchronization tests.
