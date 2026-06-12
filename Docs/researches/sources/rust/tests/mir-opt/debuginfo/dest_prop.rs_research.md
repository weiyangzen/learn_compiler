# Research: sources/rust/tests/mir-opt/debuginfo/dest_prop.rs

## Purpose
This standalone test crate is a MIR optimization test focused on debug-info-sensitive MIR behavior. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives.

## Important APIs/Data Structures
- Defined items: function `remap_debuginfo_locals`.
- Function surface: `remap_debuginfo_locals`.
- Type and value anchors: None visible in this file.

## Control Flow
- Entry and helper functions: `remap_debuginfo_locals`.
- Notable call-like expressions or macro invocations include `feature`, `custom_mir`, `StorageLive`, `Goto`, `StorageDead`, `Return`.

## Dependencies
- `use` imports: `std::intrinsics::mir::*`.
- Unstable features enabled: `core_intrinsics, custom_mir`.

## Integration Points
- compile-flags: compile-flags: -g -Zmir-enable-passes=+DeadStoreElimination-initial
- test-mir-pass: test-mir-pass: DestinationPropagation
- EMIT_MIR targets: // EMIT_MIR dest_prop.remap_debuginfo_locals.DestinationPropagation.diff
- FileCheck-style assertions: 4 lines
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.

## Test/Build Signals
- Compiletest directives present: test-mir-pass: DestinationPropagation; compile-flags: -g -Zmir-enable-passes=+DeadStoreElimination-initial.
- MIR dump expectations present (1 `EMIT_MIR` lines).
- Embedded diagnostic/FileCheck expectations present (4 assertion/comment lines).
