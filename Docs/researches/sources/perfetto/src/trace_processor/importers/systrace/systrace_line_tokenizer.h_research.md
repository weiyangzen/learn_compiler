# Research: sources/perfetto/src/trace_processor/importers/systrace/systrace_line_tokenizer.h

Source group: `group-007517-f3a9fee2ed60`
Grouped report: `Docs/researches/groups/group-007517-f3a9fee2ed60_research.md`

## `sources/perfetto/src/trace_processor/importers/systrace/systrace_line_tokenizer.h`
Purpose: declares the line tokenizer wrapper around a compiled `base::Regex`. It exposes a single `Tokenize` method from raw text to `SystraceLine`.

Study note: this is the narrowest stage in the systrace pipeline and is purely syntactic, leaving all semantics to `SystraceLineParser`.
