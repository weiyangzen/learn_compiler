# Research: sources/rust/tests/mir-opt/coroutine_storage_dead_unwind.rs

## Purpose
This standalone test crate is a MIR optimization test focused on MIR dump expectations for compiler transformation behavior. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives. Source comments identify the local concern as: Test that we generate StorageDead on unwind paths for coroutines. Basic block and local names can safely change, but the StorageDead statements should not go away.

## Important APIs/Data Structures
- Defined items: struct `Foo`; struct `Bar`; `impl Drop for Foo`.
- Function surface: `drop`, `take`, `main`.
- Type and value anchors: `Foo`, `Bar`.

## Control Flow
- Entry and helper functions: `drop`, `take`, `main`.
- Notable call-like expressions or macro invocations include `feature`, `Foo`, `Bar`.

## Dependencies
- Unstable features enabled: `coroutines, coroutine_trait, stmt_expr_attributes`.

## Integration Points
- EMIT_MIR targets: // EMIT_MIR_FOR_EACH_PANIC_STRATEGY; // EMIT_MIR coroutine_storage_dead_unwind.main-{closure#0}.StateTransform.before.mir
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.
- Panic strategy or unwind behavior is part of the observable signal; build flags and target support matter.

## Test/Build Signals
- Compiletest directives present: skip-filecheck.
- MIR dump expectations present (2 `EMIT_MIR` lines).
