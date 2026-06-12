# Research: sources/rust/tests/mir-opt/const_prop/union.rs

## Purpose
This standalone test crate is a MIR optimization test focused on constant propagation in MIR. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives. Source comments identify the local concern as: ! Tests that we can propagate into places that are projections into unions

## Important APIs/Data Structures
- Defined items: union `Un`.
- Function surface: `val`, `main`.
- Type and value anchors: `Un`.

## Control Flow
- Entry and helper functions: `val`, `main`.

## Dependencies
- No explicit external dependency is visible; the file depends mainly on the Rust standard/prelude surface and compiletest harness directives.

## Integration Points
- compile-flags: compile-flags: -Zinline-mir -Zdump-mir-exclude-alloc-bytes
- test-mir-pass: test-mir-pass: GVN
- EMIT_MIR targets: // EMIT_MIR union.main.GVN.diff
- FileCheck-style assertions: 4 lines
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.
- The file contains unsafe operations or attributes, so edits must preserve the exact operation being tested rather than merely compiling successfully.

## Test/Build Signals
- Compiletest directives present: test-mir-pass: GVN; compile-flags: -Zinline-mir -Zdump-mir-exclude-alloc-bytes.
- MIR dump expectations present (1 `EMIT_MIR` lines).
- Embedded diagnostic/FileCheck expectations present (4 assertion/comment lines).
