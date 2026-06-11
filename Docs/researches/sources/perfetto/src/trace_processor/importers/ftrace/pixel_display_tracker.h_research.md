# Research: sources/perfetto/src/trace_processor/importers/ftrace/pixel_display_tracker.h

Source group: `group-007509-79aade11814a`
Grouped report: `Docs/researches/groups/group-007509-79aade11814a_research.md`

## `sources/perfetto/src/trace_processor/importers/ftrace/pixel_display_tracker.h`
- Purpose: declares Pixel display tracker entry points and caches static string ids for names/args.
- Important symbols: five parser methods correspond one-to-one with supported DPU ftrace events.
- Dependencies/integration: depends on `protozero::ConstBytes` via included descriptors utility and storage types.
- Risks/study notes: state is only interned ids; sequencing logic lives entirely in `.cc`.
