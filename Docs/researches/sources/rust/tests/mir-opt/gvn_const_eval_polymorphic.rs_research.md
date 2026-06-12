# Research: sources/rust/tests/mir-opt/gvn_const_eval_polymorphic.rs

## Purpose
This standalone test crate is a MIR optimization test focused on MIR dump expectations for compiler transformation behavior. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives. Source comments identify the local concern as: ! Regressions test for a mis-optimization where some functions ! (`type_id` / `type_name` / `needs_drop`) could be evaluated in ! a generic context, even though their value depends on some type

## Important APIs/Data Structures
- Defined items: type alias `lib`; const `no_optimize`.
- Function surface: `generic`, `type_name_contains_i32`, `optimize_true`, `optimize_false`, `no_optimize`.
- Type and value anchors: `lib`, `no_optimize`.

## Control Flow
- Entry and helper functions: `generic`, `type_name_contains_i32`, `optimize_true`, `optimize_false`, `no_optimize`.
- Notable call-like expressions or macro invocations include `type_name_of_val`, `feature`, `as_bytes`, `len`, `Eq`.

## Dependencies
- Unstable features enabled: `const_type_name`.

## Integration Points
- compile-flags: compile-flags: --crate-type lib
- test-mir-pass: test-mir-pass: GVN
- EMIT_MIR targets: // EMIT_MIR gvn_const_eval_polymorphic.optimize_true.GVN.diff; // EMIT_MIR gvn_const_eval_polymorphic.optimize_false.GVN.diff; // EMIT_MIR gvn_const_eval_polymorphic.no_optimize.GVN.diff
- FileCheck-style assertions: 9 lines
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.

## Test/Build Signals
- Compiletest directives present: test-mir-pass: GVN; compile-flags: --crate-type lib.
- MIR dump expectations present (3 `EMIT_MIR` lines).
- Embedded diagnostic/FileCheck expectations present (9 assertion/comment lines).
