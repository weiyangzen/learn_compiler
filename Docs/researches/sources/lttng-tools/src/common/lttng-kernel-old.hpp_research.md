# Research: sources/lttng-tools/src/common/lttng-kernel-old.hpp

Source group: `group-007334-de36b144bfc1`
Grouped report: `Docs/researches/groups/group-007334-de36b144bfc1_research.md`

## `sources/lttng-tools/src/common/lttng-kernel-old.hpp`
- Purpose: preserves legacy kernel DebugFS ABI structs used to speak to older `lttng-modules` layouts.
- Important symbols: legacy packed layout equivalents such as `lttng_kernel_abi_old_context`, `_old_kprobe`, `_old_kretprobe`, `_old_event`, `_old_channel`, and related padding macros.
- Dependencies/integration: includes the current kernel ABI header for shared enums/constants, but keeps separate struct layouts without `LTTNG_PACKED`; this is ABI-compatibility glue, not business logic.
- Risks/study notes: padding constants and field order are the whole point; any accidental change breaks compatibility with older kernels/modules, so this file should be treated as wire-format/ABI data, not normal C++ structs.
