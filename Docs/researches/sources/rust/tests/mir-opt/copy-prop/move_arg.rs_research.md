# Research: sources/rust/tests/mir-opt/copy-prop/move_arg.rs

## Purpose
This standalone test crate is a MIR optimization test focused on copy propagation and storage/debuginfo preservation in MIR. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives. Source comments identify the local concern as: Test that we do not move multiple times from the same local.

## Important APIs/Data Structures
- Defined items: function `moved_and_copied`; function `moved_twice`; function `f`.
- Function surface: `moved_and_copied`, `moved_twice`, `f`.
- Type and value anchors: None visible in this file.

## Control Flow
- Entry and helper functions: `moved_and_copied`, `moved_twice`, `f`.
- Notable call-like expressions or macro invocations include `feature`, `custom_mir`, `Call`, `Move`, `ReturnTo`, `UnwindUnreachable`, `Return`, `inline`.

## Dependencies
- `use` imports: `core::intrinsics::mir::*`; `core::mem::MaybeUninit`.
- External crates: `core`.
- Unstable features enabled: `custom_mir, core_intrinsics`.

## Integration Points
- compile-flags: compile-flags: --crate-type=lib -Cpanic=abort
- test-mir-pass: test-mir-pass: CopyProp
- FileCheck-style assertions: 4 lines
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.
- The file contains unsafe operations or attributes, so edits must preserve the exact operation being tested rather than merely compiling successfully.
- Panic strategy or unwind behavior is part of the observable signal; build flags and target support matter.

## Test/Build Signals
- Compiletest directives present: test-mir-pass: CopyProp; compile-flags: --crate-type=lib -Cpanic=abort.
- Embedded diagnostic/FileCheck expectations present (4 assertion/comment lines).
