# Research: sources/rust/tests/mir-opt/building/offset_of.rs

## Purpose
This standalone test crate is a MIR optimization test focused on MIR construction for language lowering cases. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives.

## Important APIs/Data Structures
- Defined items: struct `Alpha`; struct `Beta`; struct `Gamma`; struct `Delta`; enum `Blah`; const `concrete`; const `concrete`; const `concrete`; const `concrete`; const `concrete`; const `generic`; const `generic`; const `generic`; const `generic`.
- Function surface: `concrete`, `generic`, `main`.
- Type and value anchors: `Alpha`, `Beta`, `Gamma`, `Delta`, `Blah`, `concrete`, `generic`.

## Control Flow
- Entry and helper functions: `concrete`, `generic`, `main`.
- Notable call-like expressions or macro invocations include `feature`, `Beta`, `repr`, `offset_of`, `AddWithOverflow`.

## Dependencies
- `use` imports: `std::marker::PhantomData`; `std::mem::offset_of`.
- Unstable features enabled: `offset_of_enum`.

## Integration Points
- compile-flags: compile-flags: -Zmir-opt-level=0
- EMIT_MIR targets: // EMIT_MIR_FOR_EACH_PANIC_STRATEGY
- FileCheck-style assertions: 44 lines
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.

## Test/Build Signals
- Compiletest directives present: compile-flags: -Zmir-opt-level=0.
- MIR dump expectations present (1 `EMIT_MIR` lines).
- Embedded diagnostic/FileCheck expectations present (44 assertion/comment lines).
