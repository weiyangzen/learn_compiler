# Research: sources/rust/tests/mir-opt/dataflow-const-prop/inherit_overflow.rs

## Purpose
This standalone test crate is a MIR optimization test focused on constant propagation in MIR. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives. Source comments identify the local concern as: After inlining, this will contain a `CheckedBinaryOp`. Propagating the overflow is ok as codegen will just skip emitting the panic.

## Important APIs/Data Structures
- Defined items: function `main`.
- Function surface: `main`.
- Type and value anchors: None visible in this file.

## Control Flow
- Entry and helper functions: `main`.
- Notable call-like expressions or macro invocations include `add`.

## Dependencies
- No explicit external dependency is visible; the file depends mainly on the Rust standard/prelude surface and compiletest harness directives.

## Integration Points
- compile-flags: compile-flags: -Zmir-enable-passes=+Inline
- test-mir-pass: test-mir-pass: DataflowConstProp
- EMIT_MIR targets: // EMIT_MIR_FOR_EACH_PANIC_STRATEGY; // EMIT_MIR inherit_overflow.main.DataflowConstProp.diff
- FileCheck-style assertions: 3 lines
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.
- Panic strategy or unwind behavior is part of the observable signal; build flags and target support matter.

## Test/Build Signals
- Compiletest directives present: test-mir-pass: DataflowConstProp; compile-flags: -Zmir-enable-passes=+Inline.
- MIR dump expectations present (2 `EMIT_MIR` lines).
- Embedded diagnostic/FileCheck expectations present (3 assertion/comment lines).
