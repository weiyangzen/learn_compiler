# Research: sources/rust/src/tools/unicode-table-generator/src/raw_emitter.rs

Purpose

This module owns the generic Unicode property table emission pipeline. It tries compressed bitset and skiplist encodings, accounts for generated table size, and emits the smaller lookup implementation for each property except whitespace.

Important APIs/Data Structures

- `RawEmitter { file, desc, bytes_used }` buffers generated Rust source and size metadata.
- `emit_codepoints` compares `emit_bitset` and `emit_skiplist` output and selects the smaller successful encoding.
- `emit_whitespace` delegates to the cascading whitespace map.
- `Canonicalized` stores canonical u64 bitset words, derived words, and a mapping from raw unique words to compact indices.

Control Flow

`emit_bitset` expands ranges into 64-bit buckets, deduplicates words, canonicalizes related words through rotation, inversion, rotation-plus-inversion, or shift-right mappings, chooses the best chunk length from 1 to 64 by trial emission, emits chunk maps, canonical word tables, mapping tables, and a lookup function. `emit_chunk_map` deduplicates fixed-size chunks of compressed word indices. `Canonicalized::canonicalize` greedily chooses canonical words that cover the most derived words, prioritizing zero, then encodes mapping operations into bytes.

Dependencies

It uses `fmt_list`, the skiplist emitter extension, and the cascading map extension. Standard dependencies include `BTreeMap`, `BTreeSet`, `HashMap`, `fmt`, `Write`, and `Range`.

Integration Points

`main.rs` creates a fresh `RawEmitter` for each property and embeds `emitter.file` as a generated module. `range_search.rs` provides the runtime functions referenced by emitted bitset and skiplist lookups.

Risks

The bitset encoder fails if unique words cannot fit in a `u8` index. Compression is greedy and optimized for size, so small algorithm changes can churn generated tables. The shift mapping uses a specific relationship (`a == b >> shift_by`) that must match the reconstruction logic in `bitset_search`.

Test/Build Signals

Generated file summaries list bytes, codepoint counts, range counts, and chosen encoding. Build success of generated tables plus Unicode property tests indicate the emitted lookup code is valid.
