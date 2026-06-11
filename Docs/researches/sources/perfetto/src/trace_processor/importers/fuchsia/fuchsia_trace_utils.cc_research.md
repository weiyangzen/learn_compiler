# Research: sources/perfetto/src/trace_processor/importers/fuchsia/fuchsia_trace_utils.cc

Source group: `group-007510-471c5882fad0`
Grouped report: `Docs/researches/groups/group-007510-471c5882fad0_research.md`

## `sources/perfetto/src/trace_processor/importers/fuchsia/fuchsia_trace_utils.cc`
- Purpose: implements low-level FXT decoding helpers and cursor-based safe record reads.
- Important symbols: inline-string markers, `IsInlineString`, `IsInlineThread`, overflow-aware `TicksToNs`, `ArgValue::ToStorageVariadic`, and `RecordCursor` read helpers for timestamps, strings, threads, blobs, and word ranges.
- Dependencies: `TraceStorage`, `Variadic`, `FuchsiaThreadInfo`, `base::StringView`.
- Integration role: shared utility layer used by tokenizer/parser code to decode FXT binary layout without duplicating bounds checks.
- Risks: `TicksToNs` uses manual split arithmetic and returns `-1` on zero ticks-per-second or overflow; `ReadWords` intentionally advances `word_index_` even on failure, so callers must treat a failed read as terminal for that cursor flow.
- Study notes: blob reads append only `num_bytes` while advancing by padded word count, matching FXT’s 64-bit word packing.
