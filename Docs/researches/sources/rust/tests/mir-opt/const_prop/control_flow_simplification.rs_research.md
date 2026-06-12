# Research: sources/rust/tests/mir-opt/const_prop/control_flow_simplification.rs

## Purpose
This standalone test crate is a MIR optimization test focused on constant propagation in MIR. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives.

## Important APIs/Data Structures
- Defined items: trait `NeedsDrop`; const `NEEDS`; `impl NeedsDrop for This`.
- Function surface: `hello`, `main`.
- Type and value anchors: `NeedsDrop`, `NEEDS`.

## Control Flow
- Entry and helper functions: `hello`, `main`.

## Dependencies
- No explicit external dependency is visible; the file depends mainly on the Rust standard/prelude surface and compiletest harness directives.

## Integration Points
- compile-flags: compile-flags: -Zmir-opt-level=1
- test-mir-pass: test-mir-pass: GVN
- EMIT_MIR targets: // EMIT_MIR_FOR_EACH_PANIC_STRATEGY; // EMIT_MIR control_flow_simplification.hello.GVN.diff; // EMIT_MIR control_flow_simplification.hello.runtime-optimized.after.mir
- FileCheck-style assertions: 3 lines
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.
- Panic strategy or unwind behavior is part of the observable signal; build flags and target support matter.

## Test/Build Signals
- Compiletest directives present: test-mir-pass: GVN; compile-flags: -Zmir-opt-level=1.
- MIR dump expectations present (3 `EMIT_MIR` lines).
- Embedded diagnostic/FileCheck expectations present (3 assertion/comment lines).
