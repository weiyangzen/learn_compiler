# Research: sources/perfetto/src/trace_processor/importers/fuchsia/fuchsia_trace_utils.h

Source group: `group-007510-471c5882fad0`
Grouped report: `Docs/researches/groups/group-007510-471c5882fad0_research.md`

## `sources/perfetto/src/trace_processor/importers/fuchsia/fuchsia_trace_utils.h`
- Purpose: declares FXT bitfield extraction, value container, and cursor API.
- Important symbols: `ReadField<T>`, `ArgValue` tagged union with factory/accessors for FXT arg types, `RecordCursor`.
- Dependencies: logging checks, string view, `FuchsiaRecord` types, `TraceStorage`, `Variadic`.
- Integration role: ABI-facing decoding contract for FXT import code.
- Risks: `ReadField` computes masks with bit shifts and assumes sane `begin/end`; `ArgValue` accessors rely on debug-only `PERFETTO_DCHECK` for type correctness.
- Study notes: `RecordCursor` works in fixed 64-bit “word” units regardless of host platform.
