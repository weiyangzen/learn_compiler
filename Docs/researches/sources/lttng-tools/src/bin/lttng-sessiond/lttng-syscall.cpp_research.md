# Research: sources/lttng-tools/src/bin/lttng-sessiond/lttng-syscall.cpp

Source group: `group-007319-791670c897c6`
Grouped report: `Docs/researches/groups/group-007319-791670c897c6_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/lttng-syscall.cpp`
- Purpose: populates and exposes a sessiond-side kernel syscall table plus a deduplicated listing view for client-facing syscall enumeration.
- Important symbols: global `std::vector<syscall> syscall_table`; `syscall_init_table()` parses kernel tracer output from `kernctl_syscall_list()`; `syscall_table_list()` deduplicates by syscall name across bitness using a temporary `lttng_ht`, sets `LTTNG_EVENT_FLAG_SYSCALL_32/64`, and returns `lttng_event[]`.
- Dependencies/configuration: uses kernel control helpers, URCU read guards, `syscall` type from `lttng-syscall.hpp`, and hash-table helpers.
- Integration role: initialized during kernel tracer startup in `init_kernel_tracer()` and later used to answer “list syscalls” style operations.
- Risks/study notes: parser depends on a text format emitted by the kernel tracer; duplicate-name handling merges 32/64-bit variants into a single event record with flags, so consumers must look at flags rather than assume one record per ABI.
