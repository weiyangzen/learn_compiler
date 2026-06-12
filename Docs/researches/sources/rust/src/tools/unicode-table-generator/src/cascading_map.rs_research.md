# Research: sources/rust/src/tools/unicode-table-generator/src/cascading_map.rs

Purpose

This module implements the whitespace-specific `RawEmitter::emit_cascading_map` encoding. It generates a compact lookup for Unicode whitespace codepoints by grouping codepoints by their high byte and using a 256-byte low-byte bitmap table where needed.

Important APIs/Data Structures

- `RawEmitter::emit_cascading_map(&mut self, ranges: &[Range<u32>]) -> bool` is the exported extension method used for the `White_Space` property.
- `map: [u8; 256]` records low-byte membership bits for high-byte groups with multiple whitespace codepoints.
- `HashMap<usize, Vec<u32>>` groups codepoints by `point >> 8`.
- Generated `WHITESPACE_MAP` and `lookup(c: char) -> bool` are emitted as source text into `RawEmitter.file`.

Control Flow

The method expands input ranges into individual codepoints, asserts none exceed `0x3000`, groups them by high byte, and processes high-byte groups in sorted order. Single-codepoint groups become direct match arms; multi-codepoint groups allocate one bit in the 256-byte map and generate match arms that test `WHITESPACE_MAP[c as usize & 0xff]`. It then emits the static table, const lookup function, updates byte accounting by 256, and returns `true`.

Dependencies

It depends on `crate::fmt_list` for generated-array formatting and `crate::raw_emitter::RawEmitter` for output buffering and byte accounting. Standard library dependencies are `HashMap`, `Write`, and `Range`.

Integration Points

`raw_emitter::emit_whitespace` always selects this emitter for the `White_Space` property. The generated module is inserted by `main.rs` into the final Unicode data file alongside the common `range_search.rs` helpers and other property modules.

Risks

The encoding assumes all whitespace values are at or below `0x3000`; a future Unicode change above that bound intentionally trips an assertion. `bit_for_high_byte` is a `u8` shifted for each multi-codepoint high-byte group, so too many such groups would overflow or lose bits. The method prints point counts to stdout, which can add noise to generator runs.

Test/Build Signals

Generated output should compile as a module containing `WHITESPACE_MAP` and `lookup`. The generator's emitted coretests compare the generated whitespace ranges against parsed UCD data.
