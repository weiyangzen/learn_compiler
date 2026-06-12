# Research: sources/rust/tests/mir-opt/dataflow-const-prop/ref_without_sb.rs

## Purpose
This standalone test crate is a MIR optimization test focused on constant propagation in MIR. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives. Source comments identify the local concern as: This should currently not be propagated.

## Important APIs/Data Structures
- Defined items: function `escape`; function `some_function`; function `main`.
- Function surface: `escape`, `some_function`, `main`.
- Type and value anchors: None visible in this file.

## Control Flow
- Entry and helper functions: `escape`, `some_function`, `main`.
- Notable call-like expressions or macro invocations include `inline`.

## Dependencies
- No explicit external dependency is visible; the file depends mainly on the Rust standard/prelude surface and compiletest harness directives.

## Integration Points
- test-mir-pass: test-mir-pass: DataflowConstProp
- EMIT_MIR targets: // EMIT_MIR_FOR_EACH_PANIC_STRATEGY; // EMIT_MIR ref_without_sb.main.DataflowConstProp.diff
- FileCheck-style assertions: 8 lines
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.

## Test/Build Signals
- Compiletest directives present: test-mir-pass: DataflowConstProp.
- MIR dump expectations present (2 `EMIT_MIR` lines).
- Embedded diagnostic/FileCheck expectations present (8 assertion/comment lines).
