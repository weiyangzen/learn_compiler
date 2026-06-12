# Research: sources/rust/tests/mir-opt/dead-store-elimination/cycle.rs

## Purpose
This standalone test crate is a MIR optimization test focused on dead store elimination behavior in MIR. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives. Source comments identify the local concern as: This example is interesting because the non-transitive version of `MaybeLiveLocals` would report that *all* of these stores are live.

## Important APIs/Data Structures
- Defined items: function `cond`; function `cycle`; function `main`.
- Function surface: `cond`, `cycle`, `main`.
- Type and value anchors: None visible in this file.

## Control Flow
- Entry and helper functions: `cond`, `cycle`, `main`.
- Notable call-like expressions or macro invocations include `feature`, `inline`, `custom_mir`, `Call`, `ReturnTo`, `UnwindContinue`, `Return`.

## Dependencies
- `use` imports: `std::intrinsics::mir::*`.
- Unstable features enabled: `core_intrinsics, custom_mir`.

## Integration Points
- test-mir-pass: test-mir-pass: DeadStoreElimination-initial
- EMIT_MIR targets: // EMIT_MIR cycle.cycle.DeadStoreElimination-initial.diff
- FileCheck-style assertions: 3 lines
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.

## Test/Build Signals
- Compiletest directives present: needs-unwind; test-mir-pass: DeadStoreElimination-initial.
- MIR dump expectations present (1 `EMIT_MIR` lines).
- Embedded diagnostic/FileCheck expectations present (3 assertion/comment lines).
