# Research: sources/rust/tests/mir-opt/dataflow-const-prop/aggregate_copy.rs

## Purpose
This standalone test crate is a MIR optimization test focused on constant propagation in MIR. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives. Source comments identify the local concern as: ! Verify that we manage to propagate the value of aggregate `a` even without directly mentioning ! the contained scalars.

## Important APIs/Data Structures
- Defined items: struct `in`; const `Foo`.
- Function surface: `foo`, `main`.
- Type and value anchors: `in`, `Foo`.

## Control Flow
- Entry and helper functions: `foo`, `main`.
- Notable call-like expressions or macro invocations include `switchInt`.

## Dependencies
- No explicit external dependency is visible; the file depends mainly on the Rust standard/prelude surface and compiletest harness directives.

## Integration Points
- compile-flags: compile-flags: -Zdump-mir-exclude-alloc-bytes
- test-mir-pass: test-mir-pass: DataflowConstProp
- EMIT_MIR targets: // EMIT_MIR aggregate_copy.foo.DataflowConstProp.diff
- FileCheck-style assertions: 18 lines
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.

## Test/Build Signals
- Compiletest directives present: test-mir-pass: DataflowConstProp; compile-flags: -Zdump-mir-exclude-alloc-bytes.
- MIR dump expectations present (1 `EMIT_MIR` lines).
- Embedded diagnostic/FileCheck expectations present (18 assertion/comment lines).
