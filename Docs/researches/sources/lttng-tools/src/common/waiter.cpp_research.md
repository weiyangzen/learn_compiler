# Research: sources/lttng-tools/src/common/waiter.cpp

Source group: `group-007338-5d612378cd2a`
Grouped report: `Docs/researches/groups/group-007338-5d612378cd2a_research.md`

## `sources/lttng-tools/src/common/waiter.cpp`
- Purpose: waiter/waker synchronization primitive built on URCU wait-free stacks, futexes, and atomics.
- Important symbols: `lttng::synchro::waiter::arm()`, `wait()`, `get_waker()`, `waker::wake()`, and `wait_queue::wake_all()`. Internal state flags are `WAITER_WAITING`, `WAITER_WOKEN_UP`, `WAITER_RUNNING`, `WAITER_TEARDOWN`.
- Dependencies: URCU futex/uatomic/wfstack APIs, `poll()` for teardown wait backoff, and local logging/assert macros.
- Integration role: provides a reusable blocking wakeup mechanism where waiter memory is owned by the waiting side and wakers must coordinate teardown safely.
- Risks: semantics are subtle: `wake()` assumes the state is exactly `WAITER_WAITING` on entry, and the two-phase wake/teardown protocol must be followed to avoid use-after-free; correctness depends on memory barriers and futex semantics.
- Study notes: read the comments around ownership and teardown carefully. The design busy-spins briefly before futex sleep, then busy-spins briefly before `poll()`-based teardown wait.
