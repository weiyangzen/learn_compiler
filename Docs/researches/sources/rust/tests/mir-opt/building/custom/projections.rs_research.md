# Research: sources/rust/tests/mir-opt/building/custom/projections.rs

## Purpose
This standalone test crate is a MIR optimization test focused on MIR construction for language lowering cases. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives.

## Important APIs/Data Structures
- Defined items: union `U`; type alias `RET`.
- Function surface: `unions`, `tuples`, `unwrap`, `unwrap_deref`, `set`, `simple_index`, `main`.
- Type and value anchors: `U`, `RET`.

## Control Flow
- Entry and helper functions: `unions`, `tuples`, `unwrap`, `unwrap_deref`, `set`, `simple_index`, `main`.
- Notable call-like expressions or macro invocations include `feature`, `custom_mir`, `Return`, `Field`, `Variant`, `place`, `assert_eq`.

## Dependencies
- `use` imports: `core::intrinsics::mir::*`.
- External crates: `core`.
- Unstable features enabled: `custom_mir, core_intrinsics`.

## Integration Points
- EMIT_MIR targets: // EMIT_MIR projections.unions.built.after.mir; // EMIT_MIR projections.tuples.built.after.mir; // EMIT_MIR projections.unwrap.built.after.mir; // EMIT_MIR projections.unwrap_deref.built.after.mir; // EMIT_MIR projections.set.built.after.mir; // EMIT_MIR projections.simple_index.built.after.mir
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.

## Test/Build Signals
- Compiletest directives present: skip-filecheck.
- MIR dump expectations present (6 `EMIT_MIR` lines).
