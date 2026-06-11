# Research: sources/perfetto/src/trace_processor/perfetto_sql/parser/intrinsic_macro_expansion.cc

Source group: `group-007522-a7e9975f8977`
Grouped report: `Docs/researches/groups/group-007522-a7e9975f8977_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/parser/intrinsic_macro_expansion.cc`
- Purpose: expands a small set of built-in PerfettoSQL intrinsic macros on raw token streams.
- Important symbols: tokenizer helpers `IsSkippable`/`NextNonWs`; `IntrinsicMacroExpander::SplitParenList`; `BuildApply`; `TryExpand`; supported names are `__intrinsic_stringify`, `__intrinsic_stringify_ignore_table`, and token-apply variants.
- Dependencies: `syntaqlite` tokenizer/dialect, base whitespace trimming, Perfetto logging.
- Integration role: shared by both runtime parser and lineage resolver so intrinsic macro expansion is consistent and byte-exact.
- Risks/study notes: `SplitParenList` intentionally preserves raw token text and only rejects malformed top-level structure; unknown tokens/placeholders pass through at higher layers, so correctness depends on later SQL execution/expansion stages.
