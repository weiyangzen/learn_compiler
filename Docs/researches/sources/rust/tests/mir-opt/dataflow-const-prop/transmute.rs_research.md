# Research: sources/rust/tests/mir-opt/dataflow-const-prop/transmute.rs

## Purpose
This standalone test crate is a MIR optimization test focused on constant propagation in MIR. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives.

## Important APIs/Data Structures
- Defined items: enum `Never`; union `Union32`; const `ZeroSized`; const `Box`.
- Function surface: `less_as_i8`, `from_char`, `valid_char`, `invalid_char`, `invalid_bool`, `undef_union_as_integer`, `unreachable_direct`, `unreachable_ref`, `unreachable_mut`, `unreachable_box`.
- Type and value anchors: `Never`, `Union32`, `ZeroSized`, `Box`.

## Control Flow
- Entry and helper functions: `less_as_i8`, `from_char`, `valid_char`, `invalid_char`, `invalid_bool`, `undef_union_as_integer`, `unreachable_direct`, `unreachable_ref`, `unreachable_mut`, `unreachable_box`.
- Notable call-like expressions or macro invocations include `transmute`, `u32`.

## Dependencies
- `use` imports: `std::mem::transmute`.

## Integration Points
- compile-flags: compile-flags: -O --crate-type=lib
- test-mir-pass: test-mir-pass: DataflowConstProp
- ignore: ignore-endian-big
- EMIT_MIR targets: // EMIT_MIR_FOR_EACH_BIT_WIDTH; // EMIT_MIR transmute.less_as_i8.DataflowConstProp.diff; // EMIT_MIR transmute.from_char.DataflowConstProp.diff; // EMIT_MIR transmute.valid_char.DataflowConstProp.diff; // EMIT_MIR transmute.invalid_char.DataflowConstProp.diff; // EMIT_MIR transmute.invalid_bool.DataflowConstProp.diff
- FileCheck-style assertions: 21 lines
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.
- The file contains unsafe operations or attributes, so edits must preserve the exact operation being tested rather than merely compiling successfully.

## Test/Build Signals
- Compiletest directives present: test-mir-pass: DataflowConstProp; compile-flags: -O --crate-type=lib; ignore-endian-big.
- MIR dump expectations present (11 `EMIT_MIR` lines).
- Embedded diagnostic/FileCheck expectations present (21 assertion/comment lines).
