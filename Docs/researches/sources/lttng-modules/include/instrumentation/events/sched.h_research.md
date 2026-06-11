# Research: sources/lttng-modules/include/instrumentation/events/sched.h

Source group: `group-007297-2c226a9bd1d3`
Grouped report: `Docs/researches/groups/group-007297-2c226a9bd1d3_research.md`

## `sources/lttng-modules/include/instrumentation/events/sched.h`
- Purpose: large scheduler instrumentation header mirroring many upstream `sched` tracepoints while compensating for kernel API drift.
- Important symbols: `LTTNG_MAX_PID_NS_LEVEL`; helper `__trace_sched_switch_state()` with four version-specific implementations; optional enum `task_state`; major events include `sched_waking`, `sched_wakeup`, `sched_switch`, `sched_migrate_task`, `sched_process_fork`, `sched_process_exec`, `sched_stat_*`, `sched_pi_setprio`.
- Version/config logic: extensive branching around `5.18+` `sched_switch` signature, `6.16+` `sched_process_exit`, `6.8+` `sched_stat_runtime`, `4.12+` `sched_pi_setprio`, and `CONFIG_LTTNG_EXPERIMENTAL_BITWISE_ENUM`.
- Dependencies: scheduler/task internals (`task_struct`, `task_cpu`, `task_pid`, `task_active_pid_ns`, `task_state_index`, `__task_state_index`, `current`, `pid_namespace`), plus `linux/binfmts.h` for exec tracing.
- Integration role: core execution-flow observability for LTTng, especially context switches, wakeups, PID namespace-aware forks, and latency accounting.
- Risks/study notes: this file is compatibility-critical and easy to break with upstream field/prototype changes; fork tracing uses local storage for virtual TIDs and namespace levels, so understanding `TP_locvar`/`TP_code_pre` is important when studying generated probe code.
