# Research: sources/rust/tests/mir-opt/early_otherwise_branch.rs

## Purpose
This standalone test crate is a MIR optimization test focused on MIR dump expectations for compiler transformation behavior. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives. Source comments identify the local concern as: We can't optimize it because y may be an invalid value.

## Important APIs/Data Structures
- Defined items: enum `Option2`.
- Function surface: `opt1`, `opt2`, `opt3`, `opt4`, `opt5`, `opt5_failed`, `opt5_failed_type`, `target_self`, `main`.
- Type and value anchors: `Option2`.

## Control Flow
- Entry and helper functions: `opt1`, `opt2`, `opt3`, `opt4`, `opt5`, `opt5_failed`, `opt5_failed_type`, `target_self`, `main`.
- Notable call-like expressions or macro invocations include `feature`, `discriminant`, `switchInt`, `Ne`, `custom_mir`, `Goto`, `Return`.

## Dependencies
- `use` imports: `std::intrinsics::mir::*`.
- Unstable features enabled: `custom_mir, core_intrinsics`.

## Integration Points
- compile-flags: compile-flags: -Zmir-enable-passes=+UnreachableEnumBranching
- test-mir-pass: test-mir-pass: EarlyOtherwiseBranch
- EMIT_MIR targets: // EMIT_MIR early_otherwise_branch.opt1.EarlyOtherwiseBranch.diff; // EMIT_MIR early_otherwise_branch.opt2.EarlyOtherwiseBranch.diff; // EMIT_MIR early_otherwise_branch.opt3.EarlyOtherwiseBranch.diff; // EMIT_MIR early_otherwise_branch.opt4.EarlyOtherwiseBranch.diff; // EMIT_MIR early_otherwise_branch.opt5.EarlyOtherwiseBranch.diff; // EMIT_MIR early_otherwise_branch.opt5_failed.EarlyOtherwiseBranch.diff
- FileCheck-style assertions: 49 lines
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.

## Test/Build Signals
- Compiletest directives present: test-mir-pass: EarlyOtherwiseBranch; compile-flags: -Zmir-enable-passes=+UnreachableEnumBranching.
- MIR dump expectations present (8 `EMIT_MIR` lines).
- Embedded diagnostic/FileCheck expectations present (49 assertion/comment lines).
