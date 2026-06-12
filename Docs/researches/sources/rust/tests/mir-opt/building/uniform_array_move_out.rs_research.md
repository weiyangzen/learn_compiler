# Research: sources/rust/tests/mir-opt/building/uniform_array_move_out.rs

## Purpose
This standalone test crate is a MIR optimization test focused on MIR construction for language lowering cases. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives. Source comments identify the local concern as: Can't emit `built.after` here as that contains user type annotations which contain DefId that change all the time.

## Important APIs/Data Structures
- Defined items: type alias `annotations`.
- Function surface: `move_out_from_end`, `move_out_by_subslice`, `main`.
- Type and value anchors: `annotations`.

## Control Flow
- Entry and helper functions: `move_out_from_end`, `move_out_by_subslice`, `main`.
- Notable call-like expressions or macro invocations include `new`.

## Dependencies
- No explicit external dependency is visible; the file depends mainly on the Rust standard/prelude surface and compiletest harness directives.

## Integration Points
- compile-flags: compile-flags: -Zmir-opt-level=0
- EMIT_MIR targets: // EMIT_MIR uniform_array_move_out.move_out_from_end.CleanupPostBorrowck.after.mir; // EMIT_MIR uniform_array_move_out.move_out_by_subslice.CleanupPostBorrowck.after.mir
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.

## Test/Build Signals
- Compiletest directives present: compile-flags: -Zmir-opt-level=0; skip-filecheck.
- MIR dump expectations present (2 `EMIT_MIR` lines).
