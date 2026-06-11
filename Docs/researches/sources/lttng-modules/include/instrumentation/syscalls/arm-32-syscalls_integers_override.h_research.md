# Research: sources/lttng-modules/include/instrumentation/syscalls/arm-32-syscalls_integers_override.h

Source group: `group-007297-2c226a9bd1d3`
Grouped report: `Docs/researches/groups/group-007297-2c226a9bd1d3_research.md`

## `sources/lttng-modules/include/instrumentation/syscalls/arm-32-syscalls_integers_override.h`
- Purpose: patches the auto-generated ARM 32-bit syscall set for ABI quirks and config-dependent syscall availability.
- Important symbols: `OVERRIDE_*` / `OVERRIDE_TABLE_*` masks for `CONFIG_UID16` absence; custom syscall events for `arm_fadvise64_64`, `sync_file_range2`, and `mmap2`; corresponding table overrides in `CREATE_SYSCALL_TABLE` mode.
- Endianness logic: little- vs big-endian branches rebuild 64-bit `loff_t` arguments from paired 32-bit halves in the correct order.
- Dependencies: `__BYTE_ORDER`, `CONFIG_UID16`, LTTng syscall tracepoint macros, and the generated header that includes this override file.
- Integration role: ensures ARM-specific packed-argument syscalls are traced with correct argument reconstruction rather than naive generated prototypes.
- Risks/study notes: this file is the critical exception path for 64-bit argument ABI correctness on 32-bit ARM; mistakes here would silently produce wrong offsets/lengths in traces.
