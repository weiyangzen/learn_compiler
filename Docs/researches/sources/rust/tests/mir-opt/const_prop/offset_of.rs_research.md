# Research: sources/rust/tests/mir-opt/const_prop/offset_of.rs

## Purpose
This standalone test crate is a MIR optimization test focused on constant propagation in MIR. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives.

## Important APIs/Data Structures
- Defined items: struct `Alpha`; struct `Beta`; struct `Gamma`; struct `Delta`; enum `Epsilon`; enum `Zeta`.
- Function surface: `concrete`, `generic`, `main`.
- Type and value anchors: `Alpha`, `Beta`, `Gamma`, `Delta`, `Epsilon`, `Zeta`.

## Control Flow
- Entry and helper functions: `concrete`, `generic`, `main`.
- Notable call-like expressions or macro invocations include `feature`, `Beta`, `repr`, `A`, `B`, `offset_of`.

## Dependencies
- `use` imports: `std::marker::PhantomData`; `std::mem::offset_of`.
- Unstable features enabled: `offset_of_enum`.

## Integration Points
- test-mir-pass: test-mir-pass: GVN
- EMIT_MIR targets: // EMIT_MIR_FOR_EACH_PANIC_STRATEGY; // EMIT_MIR offset_of.concrete.GVN.diff; // EMIT_MIR offset_of.generic.GVN.diff
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.

## Test/Build Signals
- Compiletest directives present: skip-filecheck; test-mir-pass: GVN.
- MIR dump expectations present (3 `EMIT_MIR` lines).
