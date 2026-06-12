# Research: sources/rust/tests/mir-opt/building/index_array_and_slice.rs

## Purpose
This standalone test crate is a MIR optimization test focused on MIR construction for language lowering cases. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives.

## Important APIs/Data Structures
- Defined items: struct `WithSliceTail`; const `N`.
- Function surface: `index_array`, `index_const_generic_array`, `index_slice`, `index_mut_slice`, `index_custom`, `main`.
- Type and value anchors: `WithSliceTail`, `N`.

## Control Flow
- Entry and helper functions: `index_array`, `index_const_generic_array`, `index_slice`, `index_mut_slice`, `index_custom`, `main`.
- Notable call-like expressions or macro invocations include `Lt`, `PtrMetadata`, `WithSliceTail`.

## Dependencies
- No explicit external dependency is visible; the file depends mainly on the Rust standard/prelude surface and compiletest harness directives.

## Integration Points
- compile-flags: compile-flags: -Zmir-opt-level=0 -C opt-level=0
- EMIT_MIR targets: // EMIT_MIR index_array_and_slice.index_array.built.after.mir; // EMIT_MIR index_array_and_slice.index_const_generic_array.built.after.mir; // EMIT_MIR index_array_and_slice.index_slice.built.after.mir; // EMIT_MIR index_array_and_slice.index_mut_slice.built.after.mir; // EMIT_MIR index_array_and_slice.index_custom.built.after.mir
- FileCheck-style assertions: 40 lines
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.

## Test/Build Signals
- Compiletest directives present: compile-flags: -Zmir-opt-level=0 -C opt-level=0.
- MIR dump expectations present (5 `EMIT_MIR` lines).
- Embedded diagnostic/FileCheck expectations present (40 assertion/comment lines).
