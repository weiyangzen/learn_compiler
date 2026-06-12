# Research: sources/rust/tests/mir-opt/early_otherwise_branch_68867.rs

## Purpose
This standalone test crate is a MIR optimization test focused on MIR dump expectations for compiler transformation behavior. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives. Source comments identify the local concern as: FIXME: This test was broken by the derefer change. example from #68867

## Important APIs/Data Structures
- Defined items: enum `ViewportPercentageLength`; type alias `CSSFloat`.
- Function surface: `try_sum`, `main`.
- Type and value anchors: `ViewportPercentageLength`, `CSSFloat`.

## Control Flow
- Entry and helper functions: `try_sum`, `main`.
- Notable call-like expressions or macro invocations include `Vw`, `Vh`, `Vmin`, `Vmax`, `discriminant`, `switchInt`.

## Dependencies
- `use` imports: `self::ViewportPercentageLength::*`.

## Integration Points
- compile-flags: compile-flags: -Zmir-enable-passes=+UnreachableEnumBranching
- test-mir-pass: test-mir-pass: EarlyOtherwiseBranch
- EMIT_MIR targets: // EMIT_MIR early_otherwise_branch_68867.try_sum.EarlyOtherwiseBranch.diff
- FileCheck-style assertions: 7 lines
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.

## Test/Build Signals
- Compiletest directives present: test-mir-pass: EarlyOtherwiseBranch; compile-flags: -Zmir-enable-passes=+UnreachableEnumBranching.
- MIR dump expectations present (1 `EMIT_MIR` lines).
- Embedded diagnostic/FileCheck expectations present (7 assertion/comment lines).
