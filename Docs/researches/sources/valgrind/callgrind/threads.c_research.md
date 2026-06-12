# Research: sources/valgrind/callgrind/threads.c

## Purpose
`threads.c` implements Callgrind's per-thread execution state management. It allocates thread records, switches Callgrind's current call/context/cost/hash state between Valgrind thread IDs, accounts for signal-handler nesting, supports thread iteration, and preserves or restores profiling state around cooperative Valgrind thread switches.

## Important APIs/Data Structures
- `ThreadId CLG_(current_tid)` records the currently loaded Valgrind thread.
- Static `thread_info **thread` stores per-thread records indexed by Valgrind thread ID.
- Static `exec_stack current_states` is the currently loaded stack of normal and signal-handler `exec_state` objects.
- `thread_info` records contain execution states, call stack, function stack, active-function array, BBCC hash, JCC hash, `lastdump_cost`, and `sighandler_cost`.
- Public APIs include `CLG_(init_threads)()`, `CLG_(get_threads)()`, `CLG_(get_current_thread)()`, `CLG_(forall_threads)()`, `CLG_(switch_thread)()`, `CLG_(run_thread)()`, `CLG_(pre_signal)()`, `CLG_(post_signal)()`, and exec-stack copy/set/init helpers.
- Internal helpers `new_thread()`, `new_exec_state()`, `push_exec_state()`, `top_exec_state()`, `exec_state_save()`, and `exec_state_restore()` allocate and preserve execution contexts.

## Control Flow
`CLG_(init_threads)()` allocates the thread pointer table and marks the current thread invalid. `CLG_(run_thread)()` first checks `--dump-every-bb` thresholds, potentially emits a profile dump, and then delegates to `CLG_(switch_thread)()`. Switching away from a valid thread saves the current `exec_state`, call stack, function stack, active-function array, and BBCC/JCC hashes. If thread separation is disabled, BBCC/JCC data is stored in thread 1 so costs are cumulated. Switching in a thread lazily allocates `thread_info`, restores its stacks and state, and similarly chooses either per-thread or shared hashes.

Signal delivery calls `CLG_(pre_signal)()`, which switches to the target thread, saves the interrupted execution state, pushes a new signal `exec_state`, zeros its cost, records the call-stack bottom, initializes `CLG_(current_state)` for a spontaneous call, and pushes a context separator. `CLG_(post_signal)()` switches back to the thread, unwinds any remaining signal-handler frames, repairs active-function and function-stack state, adds signal-handler costs into the thread's `sighandler_cost`, pops the signal exec state, and restores the interrupted state. `CLG_(run_post_signal_on_call_stack_bottom)()` triggers post-signal cleanup when stack unwinding reaches the saved signal bottom.

## Dependencies
The file includes `global.h` and `pub_tool_threadstate.h`. It relies on Callgrind stack/hash/cost/context helpers for copying current call stacks, function stacks, active-function arrays, BBCC/JCC hashes, and cost arrays. It depends on Valgrind's `VG_N_THREADS`, `VG_INVALID_THREADID`, and signal constants. It also uses command-line options such as `separate_threads` and `dump_every_bb`.

## Integration Points
- `main.c` initializes thread state in post-command-line setup and calls `CLG_(run_thread)()` through the client-code start callback.
- Valgrind signal hooks registered in `main.c` call `CLG_(pre_signal)()` and `CLG_(post_signal)()`.
- Dump and zero paths call `CLG_(forall_threads)()` to operate on each loaded thread while preserving the original current thread.
- Instrumentation and simulator helpers read `CLG_(current_state)` after this file has loaded the right per-thread exec state.
- Call-stack code can call `CLG_(run_post_signal_on_call_stack_bottom)()` while unwinding.

## Risks
The implementation assumes Valgrind tool code is cooperatively scheduled, so it does not use locks around global current-state structures. Any future preemptive execution model would require synchronization. Switching with `separate_threads` disabled intentionally aliases BBCC/JCC hashes to thread 1, so changes must preserve that aggregation rule. Signal nesting is bounded by `MAX_SIGHANDLERS`; deeper nesting asserts. `post_signal()` must repair active counts and function-stack top carefully or later contexts will be attributed to the wrong function. `CLG_(forall_threads)()` changes the current thread as it iterates and must restore the original TID.

## Test/Build Signals
Build success requires all stack, hash, and cost helper declarations from Callgrind globals. Runtime signals include stable profiling across thread switches, correct behavior with `--separate-threads` on and off, no assertion failures on signal delivery/return, correct `--dump-every-bb` dumps across thread execution, and passing thread tests such as `callgrind/tests/threads` and `threads-use` under Callgrind.
