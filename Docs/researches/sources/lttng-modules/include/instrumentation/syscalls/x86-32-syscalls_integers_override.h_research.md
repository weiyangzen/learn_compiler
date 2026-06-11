# Research: sources/lttng-modules/include/instrumentation/syscalls/x86-32-syscalls_integers_override.h

Source group: `group-007301-c52c4a4e7495`
Grouped report: `Docs/researches/groups/group-007301-c52c4a4e7495_research.md`

## `sources/lttng-modules/include/instrumentation/syscalls/x86-32-syscalls_integers_override.h`
- Purpose: x86-32-specific corrections and suppressions for the generated integer syscall catalog.
- Important symbols/config: when `CONFIG_UID16` is absent, it disables all legacy 16-bit UID/GID syscall events and table entries with `OVERRIDE_32_*` and `OVERRIDE_TABLE_32_*`. It replaces internal `mmap_pgoff` handling with exported `mmap2`, adds a hand-written `sync_file_range` decoder that reconstructs 64-bit offsets from low/high 32-bit halves, and supplies matching table overrides.
- Dependencies: LTTng tracepoint macros and x86-32 ABI knowledge around `mmap2` and split 64-bit arguments.
- Integration role: prevents exposing dead legacy syscalls on kernels without `CONFIG_UID16`, and normalizes tracing to the user-visible x86-32 ABI rather than kernel-internal naming.
- Risks/study notes: this file is a good map of where generic generation is not ABI-accurate enough for x86-32. The low/high recomposition logic is essential for correct analysis of split 64-bit arguments; any mismatch here would silently corrupt decoded offsets and lengths in traces.
