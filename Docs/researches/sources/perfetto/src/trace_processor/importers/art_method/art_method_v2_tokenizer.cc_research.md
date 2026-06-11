# Research: sources/perfetto/src/trace_processor/importers/art_method/art_method_v2_tokenizer.cc

Source group: `group-007502-c87c09b82021`
Grouped report: `Docs/researches/groups/group-007502-c87c09b82021_research.md`

## `sources/perfetto/src/trace_processor/importers/art_method/art_method_v2_tokenizer.cc`
- Purpose: tokenizer for a newer ART method trace v2 format using compact binary opcodes and signed LEB128 deltas.
- Important symbols/config: parses a fixed 32-byte header with TSC timing data; opcodes cover thread info, method info, trace entries, and summary; `DecodeSignedLeb128` is the core variable-length delta decoder; method exits infer the method ID from a per-thread stack.
- Dependencies/integration: emits `ArtMethodEvent`s through `ArtMethodParser`, converts timestamps with `clock_tracker`, and writes parsed summary key/value pairs into `metadata_tracker`.
- Risks/study notes: dual-clock mode currently ignores the second timestamp except for skipping it; method-stack underflow falls back to `prev_method_value`, which is a recovery heuristic rather than guaranteed-correct reconstruction; summary completeness is detected by finding `*end` in a buffered string, so malformed summaries can keep the trace “incomplete.”
