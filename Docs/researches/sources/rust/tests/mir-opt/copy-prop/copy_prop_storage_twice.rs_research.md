# Research: sources/rust/tests/mir-opt/copy-prop/copy_prop_storage_twice.rs

## Purpose
This standalone test crate is a MIR optimization test focused on copy propagation and storage/debuginfo preservation in MIR. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives. Source comments identify the local concern as: Check that we remove the storage statements if the head becomes uninitialized before it is used again.

## Important APIs/Data Structures
- Defined items: function `dead_twice`; function `live_twice`; function `opaque`.
- Function surface: `dead_twice`, `live_twice`, `opaque`.
- Type and value anchors: None visible in this file.

## Control Flow
- Entry and helper functions: `dead_twice`, `live_twice`, `opaque`.
- Notable call-like expressions or macro invocations include `feature`, `custom_mir`, `StorageLive`, `Call`, `Move`, `ReturnTo`, `UnwindUnreachable`, `StorageDead`, `Return`, `inline`.

## Dependencies
- `use` imports: `std::intrinsics::mir::*`.
- Unstable features enabled: `custom_mir, core_intrinsics`.

## Integration Points
- compile-flags: compile-flags: -Zlint-mir=false
- test-mir-pass: test-mir-pass: CopyProp
- EMIT_MIR targets: // EMIT_MIR copy_prop_storage_twice.dead_twice.CopyProp.diff; // EMIT_MIR copy_prop_storage_twice.live_twice.CopyProp.diff
- FileCheck-style assertions: 11 lines
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.

## Test/Build Signals
- Compiletest directives present: test-mir-pass: CopyProp; compile-flags: -Zlint-mir=false.
- MIR dump expectations present (2 `EMIT_MIR` lines).
- Embedded diagnostic/FileCheck expectations present (11 assertion/comment lines).
