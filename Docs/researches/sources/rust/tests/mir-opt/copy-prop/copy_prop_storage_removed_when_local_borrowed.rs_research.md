# Research: sources/rust/tests/mir-opt/copy-prop/copy_prop_storage_removed_when_local_borrowed.rs

## Purpose
This standalone test crate is a MIR optimization test focused on copy propagation and storage/debuginfo preservation in MIR. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives. Source comments identify the local concern as: ! Check that we remove the storage statements if one of the locals is borrowed, ! and the head isn't borrowed.

## Important APIs/Data Structures
- Defined items: function `f`.
- Function surface: `f`.
- Type and value anchors: None visible in this file.

## Control Flow
- Entry and helper functions: `f`.
- Notable call-like expressions or macro invocations include `feature`, `custom_mir`, `StorageLive`, `StorageDead`, `Return`.

## Dependencies
- `use` imports: `std::intrinsics::mir::*`; `std::marker::Freeze`.
- Unstable features enabled: `custom_mir, core_intrinsics, freeze`.

## Integration Points
- test-mir-pass: test-mir-pass: CopyProp
- EMIT_MIR targets: // EMIT_MIR copy_prop_storage_removed_when_local_borrowed.f.CopyProp.diff
- FileCheck-style assertions: 5 lines
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.

## Test/Build Signals
- Compiletest directives present: test-mir-pass: CopyProp.
- MIR dump expectations present (1 `EMIT_MIR` lines).
- Embedded diagnostic/FileCheck expectations present (5 assertion/comment lines).
