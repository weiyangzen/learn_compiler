# Research: sources/rust/tests/mir-opt/building/custom/terminators.rs

## Purpose
This standalone test crate is a MIR optimization test focused on MIR construction for language lowering cases. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives.

## Important APIs/Data Structures
- Defined items: struct `WriteOnDrop`; `impl Drop for WriteOnDrop<'a>`.
- Function surface: `ident`, `direct_call`, `tail_call`, `indirect_call`, `drop`, `drop_first`, `drop_second`, `assert_nonzero`, `main`.
- Type and value anchors: `WriteOnDrop`.

## Control Flow
- Entry and helper functions: `ident`, `direct_call`, `tail_call`, `indirect_call`, `drop`, `drop_first`, `drop_second`, `assert_nonzero`, `main`.
- Notable call-like expressions or macro invocations include `feature`, `custom_mir`, `Call`, `ReturnTo`, `UnwindContinue`, `Return`, `TailCall`, `f`, `Drop`, `Move`, `Unreachable`, `assert_eq`, `WriteOnDrop`.

## Dependencies
- `use` imports: `core::intrinsics::mir::*`.
- External crates: `core`.
- Unstable features enabled: `custom_mir, core_intrinsics`.

## Integration Points
- EMIT_MIR targets: // EMIT_MIR terminators.direct_call.built.after.mir; // EMIT_MIR terminators.tail_call.built.after.mir; // EMIT_MIR terminators.indirect_call.built.after.mir; // EMIT_MIR terminators.drop_first.built.after.mir; // EMIT_MIR terminators.drop_second.built.after.mir; // EMIT_MIR terminators.assert_nonzero.built.after.mir
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.

## Test/Build Signals
- Compiletest directives present: skip-filecheck.
- MIR dump expectations present (6 `EMIT_MIR` lines).
