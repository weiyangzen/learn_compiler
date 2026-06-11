# Research: sources/lttng-modules/src/lttng-syscalls-extractor.c

Source group: `group-007308-be8d16c6f383`
Grouped report: `Docs/researches/groups/group-007308-be8d16c6f383_research.md`

## `sources/lttng-modules/src/lttng-syscalls-extractor.c`
Purpose: debugfs helper module that dumps kernel `syscall_metadata` to a text file.

Important symbols/configuration: compile-time hard requirements on `CONFIG_FTRACE_SYSCALLS`, `CONFIG_KALLSYMS_ALL`, and `CONFIG_DEBUG_FS`; resolves `__start_syscalls_metadata` and `__stop_syscalls_metadata` with `wrapper_kallsyms_lookup_name()`; `lse_debug_show()` prints syscall name, number, arg count, arg types, and names.

Dependencies: kernel debugfs, `trace/syscall.h`, kallsyms wrapper, seq_file, and architecture syscall numbering.

Integration role: offline/introspection utility, not part of normal tracing fast paths. It exposes kernel syscall metadata under `debugfs/lttng/syscalls-extractor`.

Risks: depends on kallsyms visibility and internal kernel metadata symbol names; output format is ad hoc text, so tooling consuming it must tolerate change.

Study notes: this file is a research aid for syscall metadata generation, useful for understanding where the syscall instrumentation headers ultimately derive their shapes.
