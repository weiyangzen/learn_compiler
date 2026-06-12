# Research: sources/rust/tests/mir-opt/building/custom/enums.rs

## Purpose
This standalone test crate is a MIR optimization test focused on MIR construction for language lowering cases. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives.

## Important APIs/Data Structures
- Defined items: enum `Bool`.
- Function surface: `switch_bool`, `switch_option`, `switch_option_repr`, `set_discr`, `set_discr_repr`, `main`.
- Type and value anchors: `Bool`.

## Control Flow
- Entry and helper functions: `switch_bool`, `switch_option`, `switch_option_repr`, `set_discr`, `set_discr_repr`, `main`.
- Notable call-like expressions or macro invocations include `feature`, `custom_mir`, `Return`, `Discriminant`, `repr`, `SetDiscriminant`, `assert_eq`, `matches`.

## Dependencies
- `use` imports: `core::intrinsics::mir::*`.
- External crates: `core`.
- Unstable features enabled: `custom_mir, core_intrinsics`.

## Integration Points
- EMIT_MIR targets: // EMIT_MIR enums.switch_bool.built.after.mir; // EMIT_MIR enums.switch_option.built.after.mir; // EMIT_MIR enums.switch_option_repr.built.after.mir; // EMIT_MIR enums.set_discr.built.after.mir; // EMIT_MIR enums.set_discr_repr.built.after.mir
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.

## Test/Build Signals
- Compiletest directives present: skip-filecheck.
- MIR dump expectations present (5 `EMIT_MIR` lines).
