# Research: sources/rust/tests/mir-opt/dataflow-const-prop/boolean_identities.rs

## Purpose
This standalone test crate is a MIR optimization test focused on constant propagation in MIR. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives.

## Important APIs/Data Structures
- Defined items: function `test`; function `main`.
- Function surface: `test`, `main`.
- Type and value anchors: None visible in this file.

## Control Flow
- Entry and helper functions: `test`, `main`.
- Notable call-like expressions or macro invocations include `BitAnd`, `BitOr`.

## Dependencies
- No explicit external dependency is visible; the file depends mainly on the Rust standard/prelude surface and compiletest harness directives.

## Integration Points
- test-mir-pass: test-mir-pass: DataflowConstProp
- EMIT_MIR targets: // EMIT_MIR boolean_identities.test.DataflowConstProp.diff
- FileCheck-style assertions: 7 lines
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.

## Test/Build Signals
- Compiletest directives present: test-mir-pass: DataflowConstProp.
- MIR dump expectations present (1 `EMIT_MIR` lines).
- Embedded diagnostic/FileCheck expectations present (7 assertion/comment lines).
