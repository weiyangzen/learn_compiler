# Research: sources/rust/tests/mir-opt/copy-prop/non_dominate.rs

## Purpose
This standalone test crate is a MIR optimization test focused on copy propagation and storage/debuginfo preservation in MIR. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives. Source comments identify the local concern as: This assignment to `a` does not dominate the use in `bb3`. It should not be replaced by `b`.

## Important APIs/Data Structures
- Defined items: function `f`; function `main`.
- Function surface: `f`, `main`.
- Type and value anchors: None visible in this file.

## Control Flow
- Entry and helper functions: `f`, `main`.
- Notable call-like expressions or macro invocations include `feature`, `allow`, `custom_mir`, `Goto`, `Return`, `assert_eq`.

## Dependencies
- `use` imports: `core::intrinsics::mir::*`.
- External crates: `core`.
- Unstable features enabled: `custom_mir, core_intrinsics`.

## Integration Points
- test-mir-pass: test-mir-pass: CopyProp
- EMIT_MIR targets: // EMIT_MIR non_dominate.f.CopyProp.diff
- FileCheck-style assertions: 5 lines
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.

## Test/Build Signals
- Compiletest directives present: test-mir-pass: CopyProp.
- MIR dump expectations present (1 `EMIT_MIR` lines).
- Embedded diagnostic/FileCheck expectations present (5 assertion/comment lines).
