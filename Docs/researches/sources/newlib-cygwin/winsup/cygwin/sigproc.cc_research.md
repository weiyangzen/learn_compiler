# Research: sources/newlib-cygwin/winsup/cygwin/sigproc.cc

## Purpose
This file implements Cygwin's internal signal transport, pending-signal queue, signal thread, and child-process wait bookkeeping. It is the core runtime layer used by `signal.cc`, spawn/exec/fork paths, wait functions, and signalfd/select integration.

## Important APIs/data structures
- Global signal action table: `global_sigs`, allocated by `sigalloc` and repaired by `signal_fixup_after_exec`.
- Child bookkeeping: `child_procs`, `chld_procs`, `waitq_head`, `proc_subproc`, `proc_terminate`, `checkstate`, `remove_proc`, and `stopped_or_terminated`.
- Signal transport handles: `my_sendsig`, `my_readsig`, `my_pendingsigs_evt`, `sigflush_evt`, and `sigflush_done_evt`.
- Pending queue: `pending_signals sigq`, storing `sigpacket` entries with a fixed `SIGQUEUE_MAX` pool and SRW lock.
- Signal sending APIs: `sig_send(_pinfo *, int, _cygtls *)` and `sig_send(_pinfo *, siginfo_t &, _cygtls *)`.
- Signal thread: `wait_sig`, started by `sigproc_init`.
- Exec/fork support classes and methods include `child_info`, `child_info_fork`, `child_info_spawn`, `cygheap_exec_info`, `record_children`, and `reattach_children`.

## Control flow
`sigproc_init` creates the per-process signal pipe, publishes the send handle in `myself`, creates events used for pending signals and fast flushing, initializes the subprocess mutex, and starts the `wait_sig` cygthread.

`sig_send` determines whether a signal targets the current process or another process, validates destination state, duplicates the destination signal pipe handle when cross-process, optionally sets up commune pipes, constructs a `sigpacket`, assigns masks/wakeup handles for synchronous cases, writes the packet, and waits when the sender must observe completion.

`wait_sig` runs indefinitely reading `sigpacket`s from `my_readsig` or forcing flush packets when the pending queue needs processing. It handles internal signal codes such as `__SIGCOMMUNE`, `__SIGSTRACE`, pending-mask queries, hold/unhold, process-group updates, thread-exit serialization, and normal positive signals. Normal signals are inserted into `sigq`; flush processing walks the pending queue, invokes `sigpacket::process`, removes delivered entries, updates `my_pendingsigs_evt`, and clears waiters on `SIGCHLD`.

`pending_signals::add` preserves standard-vs-realtime ordering rules and coalesces ordinary non-`SA_SIGINFO` standard signals. `proc_subproc` serializes child addition, attachment, wait queue insertion, wait queue clearing, and exec cleanup. `stopped_or_terminated` matches wait requests against child pid/pgid criteria, constructs wait status, aggregates rusage, marks exited children reaped, and wakes waiting threads.

## Dependencies
This file depends on process shared state (`pinfo`, `_pinfo`, `myself`), Cygwin heap/TLS/thread infrastructure, Windows pipes/events/handles, low-level NT helpers, exception handling support, child-info structures, strace activation, and signal definitions from the Cygwin runtime.

## Integration points
`signal.cc` calls `sig_send`, `sig_dispatch_pending`, `sig_clear`, and `sigpending`. `select.cc` watches `my_pendingsigs_evt` through signalfd readiness. Spawn, fork, and exec paths use child-info setup, subprocess tracking, and reattachment logic. Wait functions depend on `proc_subproc` and `waitq` behavior. Strace can be activated through an internal signal packet.

## Risks
This is high-concurrency code with multiple lock domains: signal queue lock, TLS locks, process-subprocess mutex, process locks, and Windows handle waits. Deadlock avoidance is explicit in comments around nonblocking pipe writes and thread-exit handling. Queue ordering, coalescing, realtime priority, and `SA_SIGINFO` behavior must match POSIX/Linux expectations. Child reaping and exec handoff have documented races. Event state for signalfd/select must stay in sync with queued signals.

## Test/build signals
Validation should stress cross-process signals, self-signals, blocked pending signals, realtime ordering, queued `SA_SIGINFO` signals, `sigpending`, signalfd readiness, `SIGCHLD` wakeups, waitpid status for exit/stop/continue, exec handoff with unreaped children, fork child signal setup, and high signal volume near `SIGQUEUE_MAX`. Build signals include successful compilation of all child-info and signal packet definitions plus handle-protection macros.
