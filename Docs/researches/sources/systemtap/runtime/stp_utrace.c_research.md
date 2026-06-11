# Research: sources/systemtap/runtime/stp_utrace.c

Source group: `group-007659-c4991542184f`
Grouped report: `Docs/researches/groups/group-007659-c4991542184f_research.md`

## `sources/systemtap/runtime/stp_utrace.c`
- Purpose: SystemTap’s in-kernel utrace compatibility layer built on scheduler/syscall tracepoints, with optional deferred execution via `task_work` for RT kernels. It tracks per-task tracing state, attached engines, and dispatches clone/exec/syscall/death notifications.
- Important symbols/config:
  - `struct utrace`: per-task state with `attached`/`attaching` engine lists, `resume` action, `death/reap/pending_attach` flags, `refcount`, `utrace_flags`, hash linkage, and `resume_work`/`report_work`.
  - `task_utrace_table[TASK_UTRACE_TABLE_SIZE]`: hash table from `task_struct *` to `struct utrace`.
  - `STP_UTRACE_USE_TASK_WORK_QUEUE`: enabled only for `CONFIG_PREEMPT_RT*`; shifts reporting out of tracepoint context.
  - Nano allocator for deferred work: `__stp_utrace_task_work_pool`, bitmap, list, and helpers `__stp_utrace_alloc_task_work` / `__stp_utrace_free_task_work`.
  - Public engine flow is implemented by `utrace_attach_task`, `utrace_set_events`, `utrace_control`, `utrace_barrier`, `start_callback`, `finish_callback`, `utrace_reset`, `utrace_stop`.
- Dependencies:
  - Internal headers/source: [`stp_utrace.h`](sources/systemtap/runtime/stp_utrace.h), `stp_task_work.c`, `linux/stp_tracepoint.h`, `stp_helper_lock.h`.
  - Kernel APIs: tracepoints (`sched_process_fork/exit/exec`, `sys_enter/sys_exit`), RCU, task wakeup/signal helpers, `kallsyms_lookup_name` fallbacks for unexported helpers.
- Integration role:
  - `utrace_init()` resolves missing symbols and registers tracepoint handlers.
  - Tracepoint handlers look up per-task `utrace`, check `utrace_flags`, and either report immediately or queue `task_work`.
  - Shutdown path unregisters tracepoints, synchronizes, cancels task work, and frees `utrace` state.
- Risks:
  - Heavy concurrency complexity: mixed RCU, spinlocks, atomic refcounts, barrier pairing (`smp_mb/rmb/wmb`) and detached-engine state transitions.
  - Several explicit FIXME/TODOs: uncertain syscall/clone ordering fidelity, missing original clone flags, missing regs for exec, orphaned `utrace_finish_vfork`, and assumptions around death/reap timing.
  - RT path uses a fixed-size work pool (`UTRACE_TASK_WORK_POOL_SIZE`); exhaustion logs errors and drops work.
  - Some helpers depend on kallsyms-resolved unexported kernel symbols, making portability/configuration fragile.
- Study notes: read this together with [`stp_utrace.h`](sources/systemtap/runtime/stp_utrace.h); the core mental model is “hash lookup -> engine list callback pass -> aggregated resume action -> deferred resume/stop bookkeeping”.
