# Research: sources/rust/tests/mir-opt/coroutine_drop_cleanup.rs

## Purpose
This standalone test crate is a MIR optimization test focused on MIR dump expectations for compiler transformation behavior. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives. Source comments identify the local concern as: Regression test for #58892, coroutine drop shims should not have blocks spuriously marked as cleanup

## Important APIs/Data Structures
- Defined items: function `main`.
- Function surface: `main`.
- Type and value anchors: None visible in this file.

## Control Flow
- Entry and helper functions: `main`.
- Notable call-like expressions or macro invocations include `feature`, `new`.

## Dependencies
- Unstable features enabled: `coroutines, coroutine_trait, stmt_expr_attributes`.

## Integration Points
- EMIT_MIR targets: // EMIT_MIR_FOR_EACH_PANIC_STRATEGY; // EMIT_MIR coroutine_drop_cleanup.main-{closure#0}.coroutine_drop.0.mir
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.

## Test/Build Signals
- Compiletest directives present: skip-filecheck.
- MIR dump expectations present (2 `EMIT_MIR` lines).
