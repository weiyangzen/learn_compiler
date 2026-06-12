# Research: sources/rust/library/std/src/sys/sync/condvar/itron.rs

## Purpose
`condvar/itron.rs` implements condition variables for SOLID/ITRON using a user-space priority-ordered waiter queue and ITRON task sleep/wakeup primitives. It avoids relying on an OS condvar object while preserving mutex release and reacquire semantics.

## Important APIs/Data Structures
- `Condvar { waiters: SpinMutex<waiter_queue::WaiterQueue> }`.
- `notify_one()` pops one waiter and calls `abi::wup_tsk`.
- `notify_all()` drains the queue and wakes every task.
- `wait()` and `wait_timeout()` allocate a stack `Waiter`, enqueue it, unlock the mutex, sleep with `slp_tsk` or `tslp_tsk`, then relock.
- `waiter_queue::Waiter` records task ID, priority, and intrusive prev/next links.
- `WaiterQueue` maintains `head` with first/last pointers and supports insert, remove, membership test, and FIFO/priority pop.

## Control Flow
Waiters enter the spin-protected queue before unlocking the associated mutex. `notify_*` removes tasks from the queue under the same spin lock and wakes them. A woken waiter loops until its stack node is no longer queued, handling stray wake tokens. Timed wait uses `with_tmos_strong` and removes the node after timeout; the returned bool reports whether notification, not timeout, removed the waiter.

## Dependencies
- ITRON ABI calls `wup_tsk`, `slp_tsk`, and `tslp_tsk`.
- `SpinMutex`, task ID/priority helpers, and timeout conversion from `crate::sys::pal::itron`.
- `crate::sys::sync::Mutex`.

## Integration Points
- Selected by `condvar/mod.rs` for `target_os = "solid_asp3"`.
- Coordinates with the ITRON mutex backend by explicitly unlocking and locking the same `Mutex`.
- The waiter queue policy integrates with ITRON task priorities.

## Risks
- Stack-allocated waiter nodes require exact removal before the wait function returns.
- Wake token overflow (`E_QOVR`) is tolerated, but other wake failures abort because notification cannot be rolled back.
- Priority insertion and intrusive links are unsafe pointer code with queue invariants that must survive timeout and notify races.

## Test/Build Signals
- SOLID/ITRON builds should cover priority-ordered wakeups, timeout races, and repeated stray wake tokens.
- Stress tests should validate no queued stack waiter remains after timeout or notification.
