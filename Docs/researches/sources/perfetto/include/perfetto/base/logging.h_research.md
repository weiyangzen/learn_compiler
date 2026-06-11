# Research: sources/perfetto/include/perfetto/base/logging.h

Source group: `group-007461-f2770256ffd7`
Grouped report: `Docs/researches/groups/group-007461-f2770256ffd7_research.md`

## `sources/perfetto/include/perfetto/base/logging.h`
- Main logging/assertion macro layer. It computes `PERFETTO_DCHECK_IS_ON` and `PERFETTO_DLOG_IS_ON` from build flags, supports Android async-safe logging, exposes callback/log function declarations, and defines `PERFETTO_LOG`/`ELOG`/`CHECK`/`FATAL` families.
- Integration touches crash behavior and diagnostics across the codebase. Risks: behavior changes significantly by build flags and platform, `PERFETTO_IMMEDIATE_CRASH` is intentionally trap-based, and log ring-buffer crash serialization is only conditionally available.
