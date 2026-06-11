# Research: sources/perfetto/src/trace_processor/perfetto_sql/parser/intrinsic_macro_expansion.h

Source group: `group-007522-a7e9975f8977`
Grouped report: `Docs/researches/groups/group-007522-a7e9975f8977_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/parser/intrinsic_macro_expansion.h`
- Purpose: interface for the intrinsic macro expander.
- Important symbols: `ExpandStatus` enum and `IntrinsicMacroExpander` with reusable scratch tokenizer/buffers plus `body()`.
- Dependencies: `syntaqlite_perfetto.h`, STL strings/views/vectors.
- Integration role: stable reusable component for parser-side macro expansion callbacks.
- Risks/study notes: `body()` is only valid until next `TryExpand`; the class is non-copyable/non-movable because it owns parser-state resources.
