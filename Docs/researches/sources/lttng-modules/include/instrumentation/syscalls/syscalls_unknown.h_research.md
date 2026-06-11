# Research: sources/lttng-modules/include/instrumentation/syscalls/syscalls_unknown.h

Source group: `group-007301-c52c4a4e7495`
Grouped report: `Docs/researches/groups/group-007301-c52c4a4e7495_research.md`

## `sources/lttng-modules/include/instrumentation/syscalls/syscalls_unknown.h`
- Purpose: fallback trace events for syscalls that are not described by the generated/override catalogs.
- Important symbols/config: defines `UNKNOWN_SYSCALL_NRARGS` as `6`; rebinds `TP_PROBE_CB` and `TP_EVENT_NOTIFIER_PROBE_CB` separately for entry and exit events; exposes four events: `syscall_entry_unknown`, `compat_syscall_entry_unknown`, `syscall_exit_unknown`, and `compat_syscall_exit_unknown`.
- Dependencies: LTTng tracepoint macros plus `<linux/syscalls.h>`.
- Integration role: guarantees observability even when a syscall lacks ABI-specific metadata, preserving syscall id plus up to six raw arguments and optional return value.
- Risks/study notes: deliberately lossy. All arguments are captured as raw `unsigned long`, so pointer/string semantics and wider ABI nuances are unavailable. It is useful as a safety net and for spotting generator coverage gaps.
