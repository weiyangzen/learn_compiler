# Research: sources/lttng-modules/include/blacklist/kprobes.h

Source group: `group-007295-e00f64baf471`
Grouped report: `Docs/researches/groups/group-007295-e00f64baf471_research.md`

## `sources/lttng-modules/include/blacklist/kprobes.h`
- Purpose: compile-time blacklist for known buggy ARM optimized kprobes kernel ranges.
- Key symbols/config: `LTTNG_KERNEL_RANGE(...)` checks and `#error` gated on `CONFIG_ARM && CONFIG_OPTPROBES`.
- Dependencies/integration: relies on `<lttng/kernel-version.h>` macros and is meant to stop unsupported builds early.
- Risks/study notes: pure preprocessor policy; effective only if included in relevant build paths.
