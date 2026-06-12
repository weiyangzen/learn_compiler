# Research: sources/valgrind/coregrind/m_scheduler/scheduler.c

## Purpose
This file implements Valgrind's core thread scheduler. Valgrind mirrors client OS threads but serializes client execution with the CPU Big Lock, so only one client thread runs translated code or mutates shared core state at a time. The scheduler runs in each client thread and returns only when that thread exits or is forced to exit.

## Important APIs and Data Structures
The major global state is `the_BigLock`, `VG_(running_tid)`, `VG_(threads)`, `VG_(in_generated_code)`, `bbs_done`, vgdb poll state, scheduler event counters, indirect-branch translation-cache stats, and sanity-check counters.

Important exported functions include `VG_(print_scheduler_stats)`, `VG_(alloc_ThreadState)`, `VG_(acquire_BigLock)`, `VG_(release_BigLock)`, `VG_(acquire_BigLock_LL)`, `VG_(release_BigLock_LL)`, `VG_(owns_BigLock_LL)`, `VG_(exit_thread)`, `VG_(get_thread_out_of_syscall)`, `VG_(vg_yield)`, `VG_(scheduler_init_phase1)`, `VG_(scheduler_init_phase2)`, `VG_(disable_vgdb_poll)`, `VG_(force_vgdb_poll)`, `VG_(scheduler)`, `VG_(nuke_all_threads_except)`, and `VG_(sanity_check_general)`.

Key internal helpers include `maybe_progress_report`, `maybe_show_sb_profile`, `name_of_sched_event`, `block_signals`, `mostly_clear_thread_record`, `sched_fork_cleanup`, `do_pre_run_checks`, `run_thread_for_a_while`, `handle_tt_miss`, `handle_chain_me`, `handle_syscall`, `handle_extension`, `handle_noredir_jump`, `do_client_request`, and `scheduler_sanity`.

## Control Flow
Initialization phase 1 selects the lock implementation based on fair-scheduling options, creates the BigLock, clears all thread records, and allocates the main thread as tid 1. Phase 2 records the main client stack and registers fork cleanup. Fork cleanup keeps only the calling thread alive in the child, resets OS state, reinitializes the BigLock, and reacquires it.

`VG_(acquire_BigLock)` first acquires the low-level scheduler lock, marks the thread runnable, sets `VG_(running_tid)`, and updates stack tracking. `VG_(release_BigLock)` moves the thread to `VgTs_WaitSys` or `VgTs_Yielding`, clears `running_tid`, and releases the low-level lock. `VG_(exit_thread)` clears most thread state, leaves the slot zombie, and releases the lock.

`VG_(scheduler)` performs one-time vgdb startup work, blocks signals while outside client syscalls, sets a dispatch quantum, and repeatedly runs translated code through `run_thread_for_a_while`. When the dispatch counter reaches zero, it yields the BigLock, reacquires it, runs scheduler and general sanity checks, reports progress, polls signals, and resets the quantum.

`run_thread_for_a_while` resolves the guest IP to host translation code, sets up VEX event counters, marks entry into generated code, calls `VG_(disp_run_translations)` inside a scheduler setjmp boundary, handles signal longjmps, merges translation-cache stats, updates `bbs_done`, notifies tools of client-code start/stop, and polls vgdb when requested.

After each run, `VG_(scheduler)` switches on the returned trace code. It handles translation misses and chaining, client requests, extension calls, syscalls, yields, synthetic fault signals, emulation warnings/failures, instruction decode failures, cache invalidation/flush requests, and unsupported sysenter cases. Client requests are decoded from architecture-specific guest registers and either handled in core, forwarded to OS-specific request handling, or delegated to the active tool.

## Dependencies
This file is a central integration point and includes thread state, client state, address-space management, client requests, dispatch, error manager, extension, gdbserver, libc helpers, signal handling, machine state, malloc/free, options, replacemalloc, superblock profiling, stack tracking, syscalls, syswrap, tool interface, translation table, debug info, scheduler lock API, redirection, and VEX emulation notes.

## Integration Points
The BigLock integrates with `m_scheduler/sched-lock*.c` implementations. Translation execution integrates with dispatch and translation-table modules. Syscalls integrate with `VG_(client_syscall)` and OS wrappers. Signals integrate through polling, synthetic signal creation, signal masks, and scheduler longjmp handling. Client requests integrate with Valgrind headers, core services, malloc replacement callback discovery, stack registration, gdb monitor commands, dynamic option changes, and tool request handlers. Profiling integrates with `m_sbprofile.c`, and vgdb integrates with gdbserver activity polling.

## Risks
Scheduler correctness depends on precise BigLock ownership and thread status transitions; touching shared state before acquiring the lock is explicitly unsafe. The no-redirection path has a known limitation: a no-redir request must be executed immediately because the request is not recorded in guest state for later resumption. Signal longjmp handling, syscall blocking, fork cleanup, and fatal-thread nuking are race-sensitive. Architecture-specific guest register layouts for client requests and pre-run VEX state alignment assertions must remain synchronized with VEX definitions. Changes here have a broad blast radius across threading, signals, syscalls, translation, and tool callbacks.

## Test and Build Signals
Important signals include successful builds across all supported OS/architecture conditionals, scheduler startup with tid 1 as main, fair-scheduler selection behavior, multi-threaded client tests, blocking syscall wakeups through `VG_(get_thread_out_of_syscall)`, fork-with-threads cleanup, vgdb startup/polling, client request tests, syscall and signal delivery tests, translation-cache miss/chaining tests, `--trace-sched`, `--sanity-level`, `--progress-interval`, and `--profile-sbs` output. Scheduler stats should report plausible event, indirect-transfer, and major/minor scheduling counters.
