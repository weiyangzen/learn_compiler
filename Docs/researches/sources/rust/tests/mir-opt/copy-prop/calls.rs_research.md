# Research: sources/rust/tests/mir-opt/copy-prop/calls.rs

## Purpose
This standalone test crate is a MIR optimization test focused on copy propagation and storage/debuginfo preservation in MIR. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives. Source comments identify the local concern as: Check that CopyProp does propagate return values of call terminators.

## Important APIs/Data Structures
- Defined items: function `dummy`; function `nrvo`; function `multiple_edges`; function `main`.
- Function surface: `dummy`, `nrvo`, `multiple_edges`, `main`.
- Type and value anchors: None visible in this file.

## Control Flow
- Entry and helper functions: `dummy`, `nrvo`, `multiple_edges`, `main`.
- Notable call-like expressions or macro invocations include `feature`, `inline`, `StorageLive`, `StorageDead`, `custom_mir`, `Call`, `ReturnTo`, `UnwindContinue`, `Return`.

## Dependencies
- `use` imports: `std::intrinsics::mir::*`.
- Unstable features enabled: `custom_mir, core_intrinsics`.

## Integration Points
- test-mir-pass: test-mir-pass: CopyProp
- EMIT_MIR targets: // EMIT_MIR calls.nrvo.CopyProp.diff; // EMIT_MIR calls.multiple_edges.CopyProp.diff
- FileCheck-style assertions: 12 lines
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.

## Test/Build Signals
- Compiletest directives present: test-mir-pass: CopyProp; needs-unwind.
- MIR dump expectations present (2 `EMIT_MIR` lines).
- Embedded diagnostic/FileCheck expectations present (12 assertion/comment lines).
