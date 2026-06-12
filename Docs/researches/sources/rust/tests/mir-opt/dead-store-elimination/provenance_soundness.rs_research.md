# Research: sources/rust/tests/mir-opt/dead-store-elimination/provenance_soundness.rs

## Purpose
This standalone test crate is a MIR optimization test focused on dead store elimination behavior in MIR. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives. Source comments identify the local concern as: Test that we don't remove pointer to int casts or retags

## Important APIs/Data Structures
- Defined items: function `pointer_to_int`; function `main`.
- Function surface: `pointer_to_int`, `main`.
- Type and value anchors: None visible in this file.

## Control Flow
- Entry and helper functions: `pointer_to_int`, `main`.
- Notable call-like expressions or macro invocations include `usize`, `isize`.

## Dependencies
- No explicit external dependency is visible; the file depends mainly on the Rust standard/prelude surface and compiletest harness directives.

## Integration Points
- test-mir-pass: test-mir-pass: DeadStoreElimination-initial
- EMIT_MIR targets: // EMIT_MIR provenance_soundness.pointer_to_int.DeadStoreElimination-initial.diff
- FileCheck-style assertions: 3 lines
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.

## Test/Build Signals
- Compiletest directives present: test-mir-pass: DeadStoreElimination-initial.
- MIR dump expectations present (1 `EMIT_MIR` lines).
- Embedded diagnostic/FileCheck expectations present (3 assertion/comment lines).
