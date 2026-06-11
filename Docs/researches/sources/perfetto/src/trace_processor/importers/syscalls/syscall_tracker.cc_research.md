# Research: sources/perfetto/src/trace_processor/importers/syscalls/syscall_tracker.cc

Source group: `group-007517-f3a9fee2ed60`
Grouped report: `Docs/researches/groups/group-007517-f3a9fee2ed60_research.md`

## `sources/perfetto/src/trace_processor/importers/syscalls/syscall_tracker.cc`
Purpose: initializes architecture-specific syscall-number-to-name mappings. Constructor defaults to `Architecture::kUnknown`, then `SetArchitecture` populates `arch_syscall_to_string_id_` from `SyscallTable`.

Important symbols/configuration: special-cases `sys_write` and `sys_rt_sigreturn` string IDs for later behavioral quirks; unknown or missing names become synthetic `"sys_%zu"` labels. Risk/study note: the top-level TODO documents a real design limitation for 32-bit processes on 64-bit kernels because architecture is tracked globally, not per process.
