# Research: sources/rust-bindgen/bindgen/codegen/bitfield_unit_tests.rs

## Purpose
`bitfield_unit_tests.rs` validates the generated `__BindgenBitfieldUnit` helper used for C/C++ bitfield storage access. It focuses on bit order, cross-byte extraction and insertion, const-generic accessors, raw-pointer accessors, and shift-overflow regressions.

## Important APIs/Data Structures
- Imports `__BindgenBitfieldUnit` from `super::bitfield_unit`.
- `bitfield_unit_get_bit()` and `bitfield_unit_set_bit()` test individual bit reads and writes.
- `bitfield_unit_get!` and `bitfield_unit_set!` macros generate compact sets of field read/write test cases.
- Const-generic tests compare `get_const`/`set_const` and raw const methods against runtime `get`/`set`.
- `bitfield_unit_const_full_word_width()` covers native-word and 64-bit boundary cases.

## Control Flow
Tests construct small byte-array-backed bitfield units, perform reads or writes at fixed offsets and widths, and assert expected values. Macro-generated tests exhaustively cover single-byte offset/width combinations and representative cross-byte cases. Later tests compare const-generic operations to runtime operations for the same offsets and widths. The regression test checks full-width masks and non-zero shifts that previously risked debug-build shift overflow.

## Dependencies
- Depends directly on `codegen/bitfield_unit.rs`.
- Uses Rust's built-in test framework and standard assertions/printing.
- The top comment documents x86 psABI right-to-left bitfield allocation assumptions that inform expected values.

## Integration Points
- Provides direct coverage for helper code that bindgen emits into generated bindings.
- Validates behavior expected by generated bitfield getters/setters and packed raw accessors.
- Acts as a regression suite for codegen optimizations that switch from runtime offsets to const-generic offsets.

## Risks
- Expected values are primarily documented for little-endian/x86-style allocation; target-endian behavior also depends on cfg logic in the helper.
- The match-based const test enumerates selected offsets and widths rather than every possible const-generic combination.
- Tests compare raw/const methods to runtime methods in some cases, so shared bugs could survive parity checks.

## Test/Build Signals
- Passing tests indicate bitfield helper operations agree with expected bit patterns for the covered cases.
- The full-word-width test specifically signals that `(1 << width)` overflow bugs have not regressed for 32/64-bit host boundaries.
- Failures generally point to endian mapping, masking, shifting, or raw pointer storage offset mistakes.
