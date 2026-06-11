# Research: sources/perfetto/src/trace_processor/importers/ftrace/pkvm_hyp_cpu_tracker.h

Source group: `group-007509-79aade11814a`
Grouped report: `Docs/researches/groups/group-007509-79aade11814a_research.md`

## `sources/perfetto/src/trace_processor/importers/ftrace/pkvm_hyp_cpu_tracker.h`
- Purpose: declares the hypervisor event classifier/parser and its interned arg-name state.
- Important symbols: `ParseHypEvent` takes CPU, timestamp, event id, and payload; `IsPkvmHypervisorEvent` is meant for upstream dispatch filtering.
- Dependencies/integration: uses `protozero::ConstBytes`, `StringId`, and `TraceProcessorContext`.
- Risks/study notes: header typo `cput` in `ParseHypEvent` parameter name is harmless ABI-wise but signals low-level interface drift.
