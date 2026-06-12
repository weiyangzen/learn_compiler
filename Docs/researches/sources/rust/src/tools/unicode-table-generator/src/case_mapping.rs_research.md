# Research: sources/rust/src/tools/unicode-table-generator/src/case_mapping.rs

Purpose

This module generates compact lookup tables for Unicode lowercase, uppercase, and titlecase mappings. It turns parsed non-ASCII case mappings into generated Rust code that can map one input `char` to one, two, or three output `char`s.

Important APIs/Data Structures

- `generate_case_mapping(data: &UnicodeData) -> (String, [(String, usize); 3])` returns generated code plus descriptions and byte sizes for lower, upper, and title tables.
- `L1Lut` stores one `L2Lut` per Unicode plane, currently `NUM_PLANES = 2`.
- `L2Lut` separates `singles: Vec<(Range, i16)>` from `multis: Vec<(Hex<u16>, [Hex<u16>; 3])>`.
- `Range { start, len, parity }` packs step-by-1 and step-by-2 low-word ranges into four bytes.
- `HEADER` is generated runtime lookup code defining `to_lower`, `to_upper`, and `to_title`.

Control Flow

`generate_case_mapping` emits the common header and calls `generate_tables` for the three mapping maps in `UnicodeData`. `generate_tables` deconstructs each input and output codepoint into plane and low bits, asserts mappings stay in-plane, pushes either delta-encoded single mappings or explicit multi mappings, then coalesces adjacent singles first by contiguous range and then by parity-step ranges. It formats a static LUT, computes size and summary text, and returns both.

Dependencies

It depends on `UnicodeData` from `main.rs`, `fmt_helpers::Hex`, and `fmt_list`. It uses standard `BTreeMap`, formatting traits, and `RangeInclusive`.

Integration Points

`main.rs` appends the generated conversion module to the Unicode data output and includes the byte-size summaries in the generated file header. The generated APIs are used by core Unicode case-conversion logic.

Risks

`NUM_PLANES` is a hard assertion that mappings only exist in planes 0 and 1; future Unicode additions outside those planes require updating the generator and generated lookup shape. Single mappings use `i16` output deltas and assume low-word deltas fit. The binary-search comparator treats range overlap as equality, so generated ranges must remain sorted and non-overlapping.

Test/Build Signals

A good generation run produces `LOWERCASE_LUT`, `UPPERCASE_LUT`, and `TITLECASE_LUT` plus generated test data. Compile-time assertions in generated `Range::new` and runtime coretests catch malformed ranges or invalid Unicode reconstruction.
