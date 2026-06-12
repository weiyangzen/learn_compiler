# Research: sources/rust/tests/mir-opt/const_prop/switch_int.rs

## Purpose
This standalone test crate is a MIR optimization test focused on constant propagation in MIR. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives.

## Important APIs/Data Structures
- Defined items: function `foo`; function `main`.
- Function surface: `foo`, `main`.
- Type and value anchors: None visible in this file.

## Control Flow
- Entry and helper functions: `foo`, `main`.
- Notable call-like expressions or macro invocations include `inline`, `switchInt`.

## Dependencies
- No explicit external dependency is visible; the file depends mainly on the Rust standard/prelude surface and compiletest harness directives.

## Integration Points
- compile-flags: compile-flags: -Zmir-enable-passes=+SimplifyConstCondition-after-const-prop
- test-mir-pass: test-mir-pass: GVN
- EMIT_MIR targets: // EMIT_MIR_FOR_EACH_PANIC_STRATEGY; // EMIT_MIR switch_int.main.GVN.diff; // EMIT_MIR switch_int.main.SimplifyConstCondition-after-const-prop.diff
- FileCheck-style assertions: 7 lines
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.

## Test/Build Signals
- Compiletest directives present: test-mir-pass: GVN; compile-flags: -Zmir-enable-passes=+SimplifyConstCondition-after-const-prop.
- MIR dump expectations present (3 `EMIT_MIR` lines).
- Embedded diagnostic/FileCheck expectations present (7 assertion/comment lines).
