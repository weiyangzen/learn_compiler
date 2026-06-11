# Research: sources/lttng-modules/include/instrumentation/syscalls/x86-32-syscalls_integers.h

Source group: `group-007301-c52c4a4e7495`
Grouped report: `Docs/researches/groups/group-007301-c52c4a4e7495_research.md`

## `sources/lttng-modules/include/instrumentation/syscalls/x86-32-syscalls_integers.h`
- Purpose: auto-generated x86 32-bit integer-syscall trace catalog and syscall-number table.
- Important symbols/config: dual-mode generation again hinges on `CREATE_SYSCALL_TABLE`; `SC_ENTER` further changes behavior so no-argument entry syscalls can share `SC_LTTNG_TRACEPOINT_EVENT_CLASS_NOARGS(syscalls_noargs)` and instances, while non-entry mode emits full exit-side events. Includes both x86-specific and generic override headers before generated content.
- Dependencies: `<lttng/tracepoint-event.h>`, `<linux/syscalls.h>`, `x86-32-syscalls_integers_override.h`, and `syscalls_integers_override.h`.
- Integration role: x86-32 ABI coverage for integer-only syscalls, including older compat-style names (`getuid16`, `ia32_*`, `mmap_pgoff`) and newer syscalls up through the advertised generator source (`6.0.7`). The table section maps syscall names to x86-32 numbers and arities.
- Risks/study notes: because it is generated, the main study value is in structure rather than hand-written logic: no-arg class reuse, override suppression via `OVERRIDE_32_*`, and table emission via `TRACE_SYSCALL_TABLE`. Coverage and numbering are tied to the generator’s header snapshot; compare against the running kernel ABI if exact syscall inventory matters.
