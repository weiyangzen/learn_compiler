# Research: sources/rust/tests/mir-opt/copy-prop/issue_141649_debug.rs

## Purpose
This standalone test crate is a MIR optimization test focused on copy propagation and storage/debuginfo preservation in MIR. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives. Source comments identify the local concern as: ! In lower opt levels, we remove (more) storage statements using a simpler strategy.

## Important APIs/Data Structures
- Defined items: struct `S`.
- Function surface: `f_move`, `opaque`.
- Type and value anchors: `S`.

## Control Flow
- Entry and helper functions: `f_move`, `opaque`.
- Notable call-like expressions or macro invocations include `remove`, `feature`, `S`, `custom_mir`, `StorageLive`, `Call`, `Move`, `ReturnTo`, `UnwindUnreachable`, `StorageDead`, `Return`, `inline`.

## Dependencies
- `use` imports: `std::intrinsics::mir::*`.
- Unstable features enabled: `custom_mir, core_intrinsics`.

## Integration Points
- compile-flags: compile-flags: -Copt-level=0
- test-mir-pass: test-mir-pass: CopyProp
- EMIT_MIR targets: // EMIT_MIR issue_141649_debug.f_move.CopyProp.diff
- FileCheck-style assertions: 6 lines
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.

## Test/Build Signals
- Compiletest directives present: test-mir-pass: CopyProp; compile-flags: -Copt-level=0.
- MIR dump expectations present (1 `EMIT_MIR` lines).
- Embedded diagnostic/FileCheck expectations present (6 assertion/comment lines).
