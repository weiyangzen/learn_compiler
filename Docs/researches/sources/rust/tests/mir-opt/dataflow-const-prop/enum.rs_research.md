# Research: sources/rust/tests/mir-opt/dataflow-const-prop/enum.rs

## Purpose
This standalone test crate is a MIR optimization test focused on constant propagation in MIR. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives.

## Important APIs/Data Structures
- Defined items: struct `NonZeroUsize`; enum `E`; const `E`; const `C`; const `constant`; const `E`; static `C`; static `RC`.
- Function surface: `simple`, `constant`, `statics`, `mutate_discriminant`, `multiple`, `main`.
- Type and value anchors: `NonZeroUsize`, `E`, `C`, `constant`, `RC`.

## Control Flow
- Entry and helper functions: `simple`, `constant`, `statics`, `mutate_discriminant`, `multiple`, `main`.
- Notable call-like expressions or macro invocations include `feature`, `derive`, `V1`, `V2`, `switchInt`, `copy`, `NonZeroUsize`, `pattern_type`, `custom_mir`, `SetDiscriminant`, `place`, `Field`, `Variant`, `discriminant`.

## Dependencies
- `use` imports: `std::intrinsics::mir::*`.
- Unstable features enabled: `custom_mir, core_intrinsics, rustc_attrs, pattern_types, pattern_type_macro`.

## Integration Points
- compile-flags: compile-flags: -Zdump-mir-exclude-alloc-bytes
- test-mir-pass: test-mir-pass: DataflowConstProp
- EMIT_MIR targets: // EMIT_MIR_FOR_EACH_BIT_WIDTH; // EMIT_MIR enum.simple.DataflowConstProp.diff; // EMIT_MIR enum.constant.DataflowConstProp.diff; // EMIT_MIR enum.statics.DataflowConstProp.diff; // EMIT_MIR enum.mutate_discriminant.DataflowConstProp.diff; // EMIT_MIR enum.multiple.DataflowConstProp.diff
- FileCheck-style assertions: 42 lines
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.

## Test/Build Signals
- Compiletest directives present: test-mir-pass: DataflowConstProp; compile-flags: -Zdump-mir-exclude-alloc-bytes.
- MIR dump expectations present (6 `EMIT_MIR` lines).
- Embedded diagnostic/FileCheck expectations present (42 assertion/comment lines).
