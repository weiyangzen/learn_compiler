# Research: sources/rust/tests/mir-opt/early_otherwise_branch_soundness.rs

## Purpose
This standalone test crate is a MIR optimization test focused on MIR dump expectations for compiler transformation behavior. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives. Source comments identify the local concern as: Tests various cases that the `early_otherwise_branch` opt should *not* optimize From #78496

## Important APIs/Data Structures
- Defined items: enum `E`.
- Function surface: `no_downcast`, `no_deref_ptr`, `main`.
- Type and value anchors: `E`.

## Control Flow
- Entry and helper functions: `no_downcast`, `no_deref_ptr`, `main`.
- Notable call-like expressions or macro invocations include `discriminant`, `switchInt`, `null`.

## Dependencies
- No explicit external dependency is visible; the file depends mainly on the Rust standard/prelude surface and compiletest harness directives.

## Integration Points
- compile-flags: compile-flags: -Zmir-enable-passes=+UnreachableEnumBranching
- test-mir-pass: test-mir-pass: EarlyOtherwiseBranch
- EMIT_MIR targets: // EMIT_MIR early_otherwise_branch_soundness.no_downcast.EarlyOtherwiseBranch.diff; // EMIT_MIR early_otherwise_branch_soundness.no_deref_ptr.EarlyOtherwiseBranch.diff
- FileCheck-style assertions: 14 lines
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.
- The file contains unsafe operations or attributes, so edits must preserve the exact operation being tested rather than merely compiling successfully.

## Test/Build Signals
- Compiletest directives present: test-mir-pass: EarlyOtherwiseBranch; compile-flags: -Zmir-enable-passes=+UnreachableEnumBranching.
- MIR dump expectations present (2 `EMIT_MIR` lines).
- Embedded diagnostic/FileCheck expectations present (14 assertion/comment lines).
