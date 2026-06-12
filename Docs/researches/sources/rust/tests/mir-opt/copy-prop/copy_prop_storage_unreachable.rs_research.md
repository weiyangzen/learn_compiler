# Research: sources/rust/tests/mir-opt/copy-prop/copy_prop_storage_unreachable.rs

## Purpose
This standalone test crate is a MIR optimization test focused on copy propagation and storage/debuginfo preservation in MIR. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives. Source comments identify the local concern as: ! Check that we do not remove the storage statements if the head ! is uninitialized in an unreachable block.

## Important APIs/Data Structures
- Defined items: function `f`.
- Function surface: `f`.
- Type and value anchors: None visible in this file.

## Control Flow
- Entry and helper functions: `f`.
- Notable call-like expressions or macro invocations include `feature`, `custom_mir`, `StorageLive`, `StorageDead`, `Return`, `_3`.

## Dependencies
- `use` imports: `std::intrinsics::mir::*`.
- Unstable features enabled: `custom_mir, core_intrinsics`.

## Integration Points
- test-mir-pass: test-mir-pass: CopyProp
- EMIT_MIR targets: // EMIT_MIR copy_prop_storage_unreachable.f.CopyProp.diff
- FileCheck-style assertions: 4 lines
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.

## Test/Build Signals
- Compiletest directives present: test-mir-pass: CopyProp.
- MIR dump expectations present (1 `EMIT_MIR` lines).
- Embedded diagnostic/FileCheck expectations present (4 assertion/comment lines).
