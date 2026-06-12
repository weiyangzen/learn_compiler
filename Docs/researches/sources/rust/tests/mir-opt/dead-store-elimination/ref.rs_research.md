# Research: sources/rust/tests/mir-opt/dead-store-elimination/ref.rs

## Purpose
This standalone test crate is a MIR optimization test focused on dead store elimination behavior in MIR. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives.

## Important APIs/Data Structures
- Defined items: struct `Foo`.
- Function surface: `tuple`, `dead_first`.
- Type and value anchors: `Foo`.

## Control Flow
- Entry and helper functions: `tuple`, `dead_first`.

## Dependencies
- No explicit external dependency is visible; the file depends mainly on the Rust standard/prelude surface and compiletest harness directives.

## Integration Points
- test-mir-pass: test-mir-pass: DeadStoreElimination-initial
- EMIT_MIR targets: // EMIT_MIR ref.tuple.DeadStoreElimination-initial.diff; // EMIT_MIR ref.dead_first.DeadStoreElimination-initial.diff
- FileCheck-style assertions: 11 lines
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.

## Test/Build Signals
- Compiletest directives present: test-mir-pass: DeadStoreElimination-initial.
- MIR dump expectations present (2 `EMIT_MIR` lines).
- Embedded diagnostic/FileCheck expectations present (11 assertion/comment lines).
