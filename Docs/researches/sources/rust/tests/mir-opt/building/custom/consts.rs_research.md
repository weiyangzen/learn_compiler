# Research: sources/rust/tests/mir-opt/building/custom/consts.rs

## Purpose
This standalone test crate is a MIR optimization test focused on MIR construction for language lowering cases. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives.

## Important APIs/Data Structures
- Defined items: const `D`; const `C`; static `S`; static `T`.
- Function surface: `consts`, `statics`, `main`.
- Type and value anchors: `D`, `C`, `S`, `T`.

## Control Flow
- Entry and helper functions: `consts`, `statics`, `main`.
- Notable call-like expressions or macro invocations include `feature`, `custom_mir`, `Return`, `Static`, `StaticMut`.

## Dependencies
- `use` imports: `core::intrinsics::mir::*`.
- External crates: `core`.
- Unstable features enabled: `custom_mir, core_intrinsics`.

## Integration Points
- EMIT_MIR targets: // EMIT_MIR consts.consts.built.after.mir; // EMIT_MIR consts.statics.built.after.mir
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.

## Test/Build Signals
- Compiletest directives present: skip-filecheck.
- MIR dump expectations present (2 `EMIT_MIR` lines).
