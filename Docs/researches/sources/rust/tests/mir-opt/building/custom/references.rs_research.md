# Research: sources/rust/tests/mir-opt/building/custom/references.rs

## Purpose
This standalone test crate is a MIR optimization test focused on MIR construction for language lowering cases. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives.

## Important APIs/Data Structures
- Defined items: function `mut_ref`; function `immut_ref`; function `raw_pointer`; function `raw_pointer_offset`; function `main`.
- Function surface: `mut_ref`, `immut_ref`, `raw_pointer`, `raw_pointer_offset`, `main`.
- Type and value anchors: None visible in this file.

## Control Flow
- Entry and helper functions: `mut_ref`, `immut_ref`, `raw_pointer`, `raw_pointer_offset`, `main`.
- Notable call-like expressions or macro invocations include `feature`, `custom_mir`, `addr_of_mut`, `Return`, `addr_of`, `Offset`, `assert_eq`.

## Dependencies
- `use` imports: `core::intrinsics::mir::*`; `core::ptr::{addr_of, addr_of_mut}`.
- External crates: `core`.
- Unstable features enabled: `custom_mir, core_intrinsics`.

## Integration Points
- EMIT_MIR targets: // EMIT_MIR references.mut_ref.built.after.mir; // EMIT_MIR references.immut_ref.built.after.mir; // EMIT_MIR references.raw_pointer.built.after.mir; // EMIT_MIR references.raw_pointer_offset.built.after.mir
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.
- The file contains unsafe operations or attributes, so edits must preserve the exact operation being tested rather than merely compiling successfully.

## Test/Build Signals
- Compiletest directives present: skip-filecheck.
- MIR dump expectations present (4 `EMIT_MIR` lines).
