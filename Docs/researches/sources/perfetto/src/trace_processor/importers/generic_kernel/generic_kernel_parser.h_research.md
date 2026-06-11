# Research: sources/perfetto/src/trace_processor/importers/generic_kernel/generic_kernel_parser.h

Source group: `group-007510-471c5882fad0`
Grouped report: `Docs/researches/groups/group-007510-471c5882fad0_research.md`

## `sources/perfetto/src/trace_processor/importers/generic_kernel/generic_kernel_parser.h`
- Purpose: declares parser API and internal scheduling state model.
- Important symbols: public parse methods, `SchedSwitchType` enum, `pending_state_per_utid_`, interned task-state string ids.
- Dependencies: `protozero::ConstBytes`, `SchedEventState`, forward `TraceProcessorContext`.
- Integration role: stateful parser object embedded in the proto importer module.
- Risks: declares `TaskStateToStringId(size_t)` but no implementation is visible here or in the `.cc`; either unused dead API or a maintenance trap. Also relies on `UniqueTid`/`StringId` types through transitive includes.
