# Research: sources/perfetto/src/trace_processor/plugins/winscope_importer/android_input_event_parser.h

Source group: `group-007533-840bb0011f33`
Grouped report: `Docs/researches/groups/group-007533-840bb0011f33_research.md`

## `sources/perfetto/src/trace_processor/plugins/winscope_importer/android_input_event_parser.h`
- Purpose: declares the Android input-event parser and its timestamp-conversion helpers.
- Important symbols: `context_`, `args_parser_`, key constants `KERNEL_TIME_KEY`/`DOWN_TIME_KEY`, parse helpers for motion/key/window-dispatch events.
- Dependencies: trace-processor proto importer/types infrastructure and `ProtoToArgsParser`.
- Integration role: lightweight façade used by the Winscope importer when input-event packets are encountered.
- Risks: string keys are instance members rather than `static constexpr`, so every parser instance owns copies; otherwise straightforward.
- Study notes: monotonic conversion is intentionally encapsulated so all event variants share identical arg-writing behavior.
