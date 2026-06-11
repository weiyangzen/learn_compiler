# Research: sources/perfetto/src/trace_processor/importers/art_method/art_method_tokenizer.h

Source group: `group-007502-c87c09b82021`
Grouped report: `Docs/researches/groups/group-007502-c87c09b82021_research.md`

## `sources/perfetto/src/trace_processor/importers/art_method/art_method_tokenizer.h`
- Purpose: declares the legacy tokenizer, its two sub-parsers, and the thread/method lookup tables.
- Important symbols: `SubParser = variant<Detect, NonStreaming, Streaming>`, `Method`, `Thread`, and parser-state enums; `clock_` distinguishes wall vs dual clock handling.
- Integration role: single entry point that hides format divergence while presenting standard `ChunkedTraceReader` behavior.
- Risks/study notes: state is spread across parser variant plus shared maps/clock/version fields, so debugging requires tracking both global and mode-specific state machines.
