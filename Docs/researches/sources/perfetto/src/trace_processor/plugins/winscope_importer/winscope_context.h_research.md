# Research: sources/perfetto/src/trace_processor/plugins/winscope_importer/winscope_context.h

Source group: `group-007534-e3986ba08288`
Grouped report: `Docs/researches/groups/group-007534-e3986ba08288_research.md`

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/winscope_context.h`
Purpose: bundles shared winscope subsystems around a single `TraceProcessorContext`. Important fields are `shell_transitions_tracker_`, `protolog_message_decoder_`, `rect_tracker_`, and `transform_tracker_`, all initialized eagerly in the constructor. Integration role is dependency injection for winscope parsers without making each parser build its own trackers. Risks/study: members are public and mutable, so coordination is by convention rather than encapsulation.
