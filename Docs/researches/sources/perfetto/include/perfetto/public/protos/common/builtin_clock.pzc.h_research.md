# Research: sources/perfetto/include/perfetto/public/protos/common/builtin_clock.pzc.h

Source group: `group-007464-dfcf7f7ed705`
Grouped report: `Docs/researches/groups/group-007464-dfcf7f7ed705_research.md`

## `sources/perfetto/include/perfetto/public/protos/common/builtin_clock.pzc.h`
- Purpose: generated public enum for built-in clock identifiers.
- Key symbols: `enum perfetto_protos_BuiltinClock` with values like `REALTIME`, `MONOTONIC`, `BOOTTIME`, `TSC`, `TRACE_FILE`, `MAX_ID`.
- Dependencies/integration: included by trace-config and clock-snapshot generated headers.
- Risks/study notes: numeric values are wire-visible and must remain stable for compatibility.
