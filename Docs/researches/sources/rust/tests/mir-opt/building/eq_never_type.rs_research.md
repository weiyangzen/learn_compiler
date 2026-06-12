# Research: sources/rust/tests/mir-opt/building/eq_never_type.rs

## Purpose
This standalone test crate is a MIR optimization test focused on MIR construction for language lowering cases. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives. Source comments identify the local concern as: Both arguments must be references (i.e. == should auto-borrow/coerce-to-ref both arguments) (this previously was buggy due to `NeverToAny` coercion incorrectly throwing out other coercions)

## Important APIs/Data Structures
- Defined items: function `_f`; function `main`.
- Function surface: `_f`, `main`.
- Type and value anchors: None visible in this file.

## Control Flow
- Entry and helper functions: `_f`, `main`.
- Notable call-like expressions or macro invocations include `feature`, `allow`, `references`.

## Dependencies
- Unstable features enabled: `never_type`.

## Integration Points
- compile-flags: compile-flags: -Zmir-opt-level=0
- EMIT_MIR targets: // EMIT_MIR eq_never_type._f.built.after.mir
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.

## Test/Build Signals
- Compiletest directives present: compile-flags: -Zmir-opt-level=0; skip-filecheck.
- MIR dump expectations present (1 `EMIT_MIR` lines).
