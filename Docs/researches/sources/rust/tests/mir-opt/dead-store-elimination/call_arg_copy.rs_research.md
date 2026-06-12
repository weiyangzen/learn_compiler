# Research: sources/rust/tests/mir-opt/dead-store-elimination/call_arg_copy.rs

## Purpose
This standalone test crate is a MIR optimization test focused on dead store elimination behavior in MIR. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives. Source comments identify the local concern as: We have a packed struct, verify that the copy is not turned into a move.

## Important APIs/Data Structures
- Defined items: struct `Packed`.
- Function surface: `use_both`, `move_simple`, `move_packed`, `passthrough_usize`, `move_index`, `main`.
- Type and value anchors: `Packed`.

## Control Flow
- Entry and helper functions: `use_both`, `move_simple`, `move_packed`, `passthrough_usize`, `move_index`, `main`.
- Notable call-like expressions or macro invocations include `feature`, `allow`, `inline`, `repr`, `custom_mir`, `copy`, `Call`, `ReturnTo`, `UnwindContinue`, `Return`.

## Dependencies
- `use` imports: `std::intrinsics::mir::*`.
- Unstable features enabled: `core_intrinsics`; `custom_mir`.

## Integration Points
- compile-flags: compile-flags: -Zmir-enable-passes=+CopyProp
- test-mir-pass: test-mir-pass: DeadStoreElimination-final
- EMIT_MIR targets: // EMIT_MIR_FOR_EACH_PANIC_STRATEGY; // EMIT_MIR call_arg_copy.move_simple.DeadStoreElimination-final.diff; // EMIT_MIR call_arg_copy.move_packed.DeadStoreElimination-final.diff; // EMIT_MIR call_arg_copy.move_index.DeadStoreElimination-final.diff
- FileCheck-style assertions: 6 lines
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.

## Test/Build Signals
- Compiletest directives present: test-mir-pass: DeadStoreElimination-final; compile-flags: -Zmir-enable-passes=+CopyProp.
- MIR dump expectations present (4 `EMIT_MIR` lines).
- Embedded diagnostic/FileCheck expectations present (6 assertion/comment lines).
