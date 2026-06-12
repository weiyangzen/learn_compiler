# Research: sources/rust/tests/mir-opt/building/custom/aggregate_exprs.rs

## Purpose
This standalone test crate is a MIR optimization test focused on MIR construction for language lowering cases. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives.

## Important APIs/Data Structures
- Defined items: struct `Foo`; enum `Bar`; union `Onion`.
- Function surface: `tuple`, `array`, `adt`, `main`.
- Type and value anchors: `Foo`, `Bar`, `Onion`.

## Control Flow
- Entry and helper functions: `tuple`, `array`, `adt`, `main`.
- Notable call-like expressions or macro invocations include `feature`, `custom_mir`, `Return`, `Move`, `Foo`, `Field`, `Variant`, `assert_eq`.

## Dependencies
- `use` imports: `core::intrinsics::mir::*`.
- External crates: `core`.
- Unstable features enabled: `custom_mir, core_intrinsics`.

## Integration Points
- EMIT_MIR targets: // EMIT_MIR aggregate_exprs.tuple.built.after.mir; // EMIT_MIR aggregate_exprs.array.built.after.mir; // EMIT_MIR aggregate_exprs.adt.built.after.mir
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.
- The file contains unsafe operations or attributes, so edits must preserve the exact operation being tested rather than merely compiling successfully.

## Test/Build Signals
- Compiletest directives present: skip-filecheck.
- MIR dump expectations present (3 `EMIT_MIR` lines).
