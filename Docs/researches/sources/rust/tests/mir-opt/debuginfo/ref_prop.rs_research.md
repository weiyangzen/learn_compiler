# Research: sources/rust/tests/mir-opt/debuginfo/ref_prop.rs

## Purpose
This standalone test crate is a MIR optimization test focused on debug-info-sensitive MIR behavior. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives.

## Important APIs/Data Structures
- Defined items: function `remap_debuginfo_locals`; function `foo`.
- Function surface: `remap_debuginfo_locals`, `foo`.
- Type and value anchors: None visible in this file.

## Control Flow
- Entry and helper functions: `remap_debuginfo_locals`, `foo`.
- Notable call-like expressions or macro invocations include `feature`, `custom_mir`, `Return`.

## Dependencies
- `use` imports: `std::intrinsics::mir::*`.
- Unstable features enabled: `core_intrinsics, custom_mir`.

## Integration Points
- compile-flags: compile-flags: -g -Zub_checks=false -Zinline-mir -Zmir-enable-passes=+DeadStoreElimination-initial
- test-mir-pass: test-mir-pass: ReferencePropagation
- EMIT_MIR targets: // EMIT_MIR ref_prop.remap_debuginfo_locals.ReferencePropagation.diff
- FileCheck-style assertions: 5 lines
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.

## Test/Build Signals
- Compiletest directives present: test-mir-pass: ReferencePropagation; compile-flags: -g -Zub_checks=false -Zinline-mir -Zmir-enable-passes=+DeadStoreElimination-initial.
- MIR dump expectations present (1 `EMIT_MIR` lines).
- Embedded diagnostic/FileCheck expectations present (5 assertion/comment lines).
