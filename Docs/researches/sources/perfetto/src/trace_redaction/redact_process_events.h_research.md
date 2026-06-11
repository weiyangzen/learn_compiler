# Research: sources/perfetto/src/trace_redaction/redact_process_events.h

Source group: `group-007544-0ec21bbf7208`
Grouped report: `Docs/researches/groups/group-007544-0ec21bbf7208_research.md`

## `sources/perfetto/src/trace_redaction/redact_process_events.h`
- Purpose: declares `RedactProcessEvents`, a `TransformPrimitive` for process-oriented ftrace payloads.
- Important symbols: templated `emplace_modifier` and `emplace_filter` install concrete `PidCommModifier` / `PidFilter` implementations; private helpers mirror the per-event handlers in the `.cc`.
- Dependencies: includes `redact_sched_events.h` to reuse `PidFilter`/`PidCommModifier`-related types via shared redaction infrastructure, plus `trace_redaction_framework.h` for `Context` and primitive base class.
- Integration role: designed to be parameterized differently across pipeline stages without changing logic.
- Study notes/risk: comments document supported message kinds and note that `print` supports filtering only; header-level API makes it easy to misconfigure by forgetting to install `modifier_` or `filter_`, leaving only debug-check protection.
