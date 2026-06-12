# Research: sources/rust/tests/mir-opt/copy-prop/borrowed_local.rs

## Purpose
This standalone test crate is a MIR optimization test focused on copy propagation and storage/debuginfo preservation in MIR. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives. Source comments identify the local concern as: We cannot propagate the place `a`.

## Important APIs/Data Structures
- Defined items: function `opaque`; function `cmp_ref`; function `compare_address`; function `borrowed`; function `non_freeze`; function `borrow_in_loop`; function `main`.
- Function surface: `opaque`, `cmp_ref`, `compare_address`, `borrowed`, `non_freeze`, `borrow_in_loop`, `main`.
- Type and value anchors: None visible in this file.

## Control Flow
- Entry and helper functions: `opaque`, `cmp_ref`, `compare_address`, `borrowed`, `non_freeze`, `borrow_in_loop`, `main`.
- Notable call-like expressions or macro invocations include `feature`, `allow`, `eq`, `custom_mir`, `Call`, `ReturnTo`, `UnwindContinue`, `Return`, `Not`.

## Dependencies
- `use` imports: `core::intrinsics::mir::*`; `core::marker::Freeze`.
- External crates: `core`.
- Unstable features enabled: `custom_mir, core_intrinsics, freeze`.

## Integration Points
- test-mir-pass: test-mir-pass: CopyProp
- EMIT_MIR targets: // EMIT_MIR_FOR_EACH_PANIC_STRATEGY; // EMIT_MIR borrowed_local.compare_address.CopyProp.diff; // EMIT_MIR borrowed_local.borrowed.CopyProp.diff; // EMIT_MIR borrowed_local.non_freeze.CopyProp.diff; // EMIT_MIR borrowed_local.borrow_in_loop.CopyProp.diff
- FileCheck-style assertions: 38 lines
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.

## Test/Build Signals
- Compiletest directives present: test-mir-pass: CopyProp.
- MIR dump expectations present (5 `EMIT_MIR` lines).
- Embedded diagnostic/FileCheck expectations present (38 assertion/comment lines).
