# Research: sources/rust/tests/mir-opt/const_prop/indirect_mutation.rs

## Purpose
This standalone test crate is a MIR optimization test focused on constant propagation in MIR. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives. Source comments identify the local concern as: Check that we do not propagate past an indirect mutation.

## Important APIs/Data Structures
- Defined items: function `foo`; function `bar`; function `main`.
- Function surface: `foo`, `bar`, `main`.
- Type and value anchors: None visible in this file.

## Control Flow
- Entry and helper functions: `foo`, `bar`, `main`.
- Notable call-like expressions or macro invocations include `mut`, `copy`, `Eq`.

## Dependencies
- No explicit external dependency is visible; the file depends mainly on the Rust standard/prelude surface and compiletest harness directives.

## Integration Points
- test-mir-pass: test-mir-pass: GVN
- EMIT_MIR targets: // EMIT_MIR indirect_mutation.foo.GVN.diff; // EMIT_MIR indirect_mutation.bar.GVN.diff
- FileCheck-style assertions: 15 lines
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.
- The file contains unsafe operations or attributes, so edits must preserve the exact operation being tested rather than merely compiling successfully.

## Test/Build Signals
- Compiletest directives present: test-mir-pass: GVN.
- MIR dump expectations present (2 `EMIT_MIR` lines).
- Embedded diagnostic/FileCheck expectations present (15 assertion/comment lines).
