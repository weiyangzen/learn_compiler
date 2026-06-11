# Research: sources/lttng-modules/include/instrumentation/syscalls/mips-32-syscalls_pointers.h

Source group: `group-007299-84a6d4300d3f`
Grouped report: `Docs/researches/groups/group-007299-84a6d4300d3f_research.md`

## `sources/lttng-modules/include/instrumentation/syscalls/mips-32-syscalls_pointers.h`
- Purpose: auto-generated MIPS 32-bit pointer-syscall trace definitions and syscall table metadata, also generated from `mips-32-syscalls 3.18.0`.
- Important symbols/config: same `CREATE_SYSCALL_TABLE` split as the integer file; uses `SC_LTTNG_TRACEPOINT_EVENT` with `sc_in/sc_out/sc_inout` plus `ctf_user_string` for user pointers and `ctf_integer` for raw pointer/value capture; includes many legacy ABI forms (`socketcall`, `olduname`, `old_readdir`, `sysctl`) alongside newer syscalls.
- Dependencies/integration: depends on `<lttng/tracepoint-event.h>`, `<linux/syscalls.h>`, `mips-32-syscalls_pointers_override.h`, and `syscalls_pointers_override.h`; this is the companion to the integer header and carries the pointer-heavy portion of the MIPS syscall ABI.
- Risks/study notes: old ABI coverage and generator age increase drift risk versus modern kernels; pointer direction annotations materially affect trace semantics; several syscalls are expressed in multiplexed or legacy forms, so ABI study should separate “syscall name in tracepoint” from “actual kernel calling convention” when reading table rows.
