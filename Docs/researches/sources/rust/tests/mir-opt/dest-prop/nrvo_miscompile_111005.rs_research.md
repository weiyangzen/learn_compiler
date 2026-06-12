# Research: sources/rust/tests/mir-opt/dest-prop/nrvo_miscompile_111005.rs

## Purpose
This standalone test crate is a MIR optimization test focused on destination propagation in MIR. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives. Source comments identify the local concern as: This is a miscompilation, #111005 to track

## Important APIs/Data Structures
- Defined items: function `wrong`; function `main`.
- Function surface: `wrong`, `main`.
- Type and value anchors: None visible in this file.

## Control Flow
- Entry and helper functions: `wrong`, `main`.
- Notable call-like expressions or macro invocations include `feature`, `custom_mir`, `Return`, `assert_eq`.

## Dependencies
- `use` imports: `core::intrinsics::mir::*`.
- External crates: `core`.
- Unstable features enabled: `custom_mir, core_intrinsics`.

## Integration Points
- test-mir-pass: test-mir-pass: DestinationPropagation
- EMIT_MIR targets: // EMIT_MIR nrvo_miscompile_111005.wrong.DestinationPropagation.diff
- FileCheck-style assertions: 4 lines
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.

## Test/Build Signals
- Compiletest directives present: test-mir-pass: DestinationPropagation.
- MIR dump expectations present (1 `EMIT_MIR` lines).
- Embedded diagnostic/FileCheck expectations present (4 assertion/comment lines).
