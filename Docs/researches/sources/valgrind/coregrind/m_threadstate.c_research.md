# Research: sources/valgrind/coregrind/m_threadstate.c

## Purpose

`m_threadstate.c` owns the core thread-state table globals and provides small lookup, naming, validity, and counting helpers for Valgrind threads. It does not implement scheduling itself; it supplies the shared state accessors that other coregrind modules and tools use to reason about current, live, runnable, and kernel-LWP-associated threads.

## Important APIs/Data Structures

- `ThreadId VG_(running_tid)` stores the currently running Valgrind thread id, initially `VG_INVALID_THREADID`.
- `ThreadState *VG_(threads)` points to the allocated thread-state array, and `UInt VG_N_THREADS` defines its size.
- `ThreadState *VG_(inner_threads)` is declared for inner-Valgrind client-request support.
- `VG_(init_Threads)(void)` allocates the aligned thread table with `VG_(arena_memalign)`.
- `VG_(name_of_ThreadStatus)` and `VG_(name_of_VgSchedReturnCode)` convert enum values to stable diagnostic strings.
- `VG_(get_ThreadState)(ThreadId tid)` asserts table bounds and id consistency before returning `&VG_(threads)[tid]`.
- `VG_(is_valid_tid)`, `VG_(get_running_tid)`, `VG_(is_running_thread)`, `VG_(is_exiting)`, `VG_(count_living_threads)`, `VG_(count_runnable_threads)`, `VG_(lwpid_to_vgtid)`, and `VG_(lwpid_to_vgtid_dead_ok)` are the exported query helpers.

## Control Flow

Initialization is deliberately simple. `VG_(init_Threads)` allocates `VG_N_THREADS * sizeof(ThreadState)` bytes aligned to `LibVEX_GUEST_STATE_ALIGN`. For thread ids `1..VG_N_THREADS-1`, it annotates benign races on `status` and `os_state.exitcode` when inner-client-request support is enabled, then exposes the table through `VALGRIND_INNER_THREADS`. Thread id zero is treated as invalid by the validation helper.

Query functions are direct scans or assertions. `VG_(is_valid_tid)` rejects zero, ids outside the table, and slots whose status is `VgTs_Empty`. `VG_(get_ThreadState)` is stricter and asserts the stored `tid` matches the requested id. Counting functions iterate over nonzero slots and distinguish living threads from zombies/empty slots or runnable threads from all other statuses. LWP lookup first searches non-empty threads; the `_dead_ok` variant falls back to any slot with a matching saved LWP id.

## Dependencies

The file depends on core basics, `pub_core_vki.h`, `pub_core_threadstate.h` for `ThreadState`, `ThreadStatus`, `ThreadId`, and scheduler return-code declarations, `pub_core_mallocfree.h` for arena allocation, `pub_core_libcassert.h` for assertions, and `pub_core_inner.h` plus Helgrind annotations when `ENABLE_INNER_CLIENT_REQUEST` is set.

## Integration Points

Scheduler, signal, syswrap, dispatch, and tool callbacks can use these helpers to map between Valgrind thread ids and OS LWP ids, validate thread handles, find the current running thread, and count runnable/living work. Tools see `VG_(get_running_tid)` as the sanctioned way to ask which thread is currently executing. Inner-Valgrind support relies on the initialization annotations to avoid false race reports on intentionally shared thread-status fields.

## Risks

Most functions assume the thread table has already been initialized and that each occupied slot's `tid` field is self-consistent. Calling `VG_(get_ThreadState)` with an invalid, empty, or stale id is an assertion failure, not a recoverable error. Scans are linear over `VG_N_THREADS`, which is acceptable for core bookkeeping but not suitable for hot paths with very large thread limits. `VG_(is_running_thread)` checks `VG_(running_tid)` and `VgTs_Runnable`, but the commented-out kernel `gettid` check means it relies on scheduler locking discipline rather than verifying the host thread directly.

## Test/Build Signals

Build signals are mostly header/type consistency with `pub_core_threadstate.h` and optional inner-client-request annotations. Runtime tests should cover thread-table initialization, rejection of thread id zero and empty slots, correct names for all known `ThreadStatus` and `VgSchedReturnCode` values, living/runnable counts across status transitions, and LWP lookup before and after a thread becomes dead or empty. Assertion-enabled builds are valuable because several invariants are intentionally enforced with `vg_assert`.
