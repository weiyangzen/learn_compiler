# Research: sources/perfetto/protos/perfetto/trace_processor/stack.proto

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/perfetto/trace_processor/stack.proto`
Purpose: compact representation of a stack for flame charts/pprof-style outputs. Important symbols: `Stack`, nested `Entry` oneof (`name`, `callsite_id`, `annotated_callsite_id`, `frame_id`). Integration role: descriptor-emitted auxiliary schema used by trace-processor outputs. Risks/study: “leaf at index 0” is the key ordering rule, and entries may represent entire callstacks indirectly.
