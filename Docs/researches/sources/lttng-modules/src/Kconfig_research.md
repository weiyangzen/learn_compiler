# Research: sources/lttng-modules/src/Kconfig

Source group: `group-007305-9be76163890a`
Grouped report: `Docs/researches/groups/group-007305-9be76163890a_research.md`

## `sources/lttng-modules/src/Kconfig`
Purpose: exposes LTTng kernel options to Kconfig. Important symbols: `LTTNG` tristate, `LTTNG_EXPERIMENTAL_BITWISE_ENUM`, and `LTTNG_SYSCALLS_EXTRACTOR`, plus inclusion of `src/tests/Kconfig`. Dependencies/integration: selected by `scripts/built-in.sh` or module builds; `LTTNG` selects `TRACING` and gates most objects in `Kbuild`. Risks/study notes: help text marks syscall extractor as development-only and experimental bitwise enums as trace-viewer-warning-producing.
