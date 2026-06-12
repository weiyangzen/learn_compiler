# Research: sources/rust/src/tools/unicode-table-generator/src/skiplist.rs

Purpose

This module emits skiplist-style compressed lookup tables for Unicode property ranges. It is the alternative to bitset emission when range gap encoding is smaller.

Important APIs/Data Structures

- Local `ShortOffsetRunHeader { start_index: u16, prefix_sum: u32 }` mirrors the packed generated type from `range_search.rs`.
- `RawEmitter::emit_skiplist(&mut self, ranges: &[Range<u32>])` writes `SHORT_OFFSET_RUNS`, `OFFSETS`, and lookup code.
- `coded_offsets: Vec<u8>` stores small deltas; `short_offset_runs` indexes runs ending at large deltas.

Control Flow

The emitter converts each range boundary into deltas from the previous boundary, appends a sentinel larger than any valid char, and splits the delta stream into runs of `u8`-sized offsets terminated by large offsets. Each large offset records a header containing the coded-offset start index and running prefix sum, then a zero placeholder preserves membership parity. It emits generated static arrays and either a fast lower-bound wrapper plus outlined slow path or a direct lookup, depending on the first codepoint.

Dependencies

It depends on `fmt_list`, `RawEmitter`, formatting traits, and `Range`. The generated lookup depends on `ShortOffsetRunHeader` and `skip_search` from the included `range_search.rs`.

Integration Points

`raw_emitter::emit_codepoints` clones the current emitter, invokes `emit_skiplist`, and selects it if it beats bitset size or bitset packing fails. The generated skiplist modules become property modules in core Unicode data.

Risks

The packed header has hard limits: start indices must fit in 11 bits and prefix sums in 21 bits. The algorithm relies on an appended sentinel and parity-preserving placeholder to make membership checks correct. If future Unicode sets become much larger or denser, these assumptions may need revisiting.

Test/Build Signals

Generated code includes const assertions that the sentinel and start indices satisfy `skip_search` safety preconditions. Unicode property tests generated from the same ranges validate lookup correctness.
