# Research: sources/rust/tests/mir-opt/copy-prop/mutate_through_pointer.rs

## Purpose
This standalone test crate is a MIR optimization test focused on copy propagation and storage/debuginfo preservation in MIR. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives. Source comments identify the local concern as: This attempts to mutate `a` via a pointer derived from `addr_of!(a)`. That is UB according to Miri. However, the decision to make this UB - and to allow rustc to rely on that fact for the purpose of optimizations - has not been

## Important APIs/Data Structures
- Defined items: function `f`; function `main`.
- Function surface: `f`, `main`.
- Type and value anchors: None visible in this file.

## Control Flow
- Entry and helper functions: `f`, `main`.
- Notable call-like expressions or macro invocations include `addr_of`, `feature`, `allow`, `custom_mir`, `addr_of_mut`, `Return`, `assert_eq`.

## Dependencies
- `use` imports: `core::intrinsics::mir::*`.
- External crates: `core`.
- Unstable features enabled: `custom_mir, core_intrinsics`.

## Integration Points
- test-mir-pass: test-mir-pass: CopyProp
- EMIT_MIR targets: // EMIT_MIR mutate_through_pointer.f.CopyProp.diff
- FileCheck-style assertions: 4 lines
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.

## Test/Build Signals
- Compiletest directives present: test-mir-pass: CopyProp.
- MIR dump expectations present (1 `EMIT_MIR` lines).
- Embedded diagnostic/FileCheck expectations present (4 assertion/comment lines).
