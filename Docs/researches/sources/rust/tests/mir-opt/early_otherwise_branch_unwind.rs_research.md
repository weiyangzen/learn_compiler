# Research: sources/rust/tests/mir-opt/early_otherwise_branch_unwind.rs

## Purpose
This standalone test crate is a MIR optimization test focused on MIR dump expectations for compiler transformation behavior. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives. Source comments identify the local concern as: We find a matching pattern in the unwind path, and we need to create a cleanup BB for this case to meet the unwind invariants rule. NB: This transform is not happening currently.

## Important APIs/Data Structures
- Defined items: function `unwind`; function `poll`.
- Function surface: `unwind`, `poll`.
- Type and value anchors: None visible in this file.

## Control Flow
- Entry and helper functions: `unwind`, `poll`.
- Notable call-like expressions or macro invocations include `Ready`.

## Dependencies
- `use` imports: `std::task::Poll`.

## Integration Points
- compile-flags: compile-flags: -Zmir-enable-passes=+GVN,+SimplifyLocals-after-value-numbering
- test-mir-pass: test-mir-pass: EarlyOtherwiseBranch
- EMIT_MIR targets: // EMIT_MIR early_otherwise_branch_unwind.unwind.EarlyOtherwiseBranch.diff; // EMIT_MIR early_otherwise_branch_unwind.poll.EarlyOtherwiseBranch.diff
- FileCheck-style assertions: 8 lines
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.
- Panic strategy or unwind behavior is part of the observable signal; build flags and target support matter.

## Test/Build Signals
- Compiletest directives present: test-mir-pass: EarlyOtherwiseBranch; compile-flags: -Zmir-enable-passes=+GVN,+SimplifyLocals-after-value-numbering; needs-unwind.
- MIR dump expectations present (2 `EMIT_MIR` lines).
- Embedded diagnostic/FileCheck expectations present (8 assertion/comment lines).
