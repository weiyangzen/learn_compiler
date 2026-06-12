# Research: sources/rust/tests/mir-opt/coroutine_tiny.rs

## Purpose
This standalone test crate is a MIR optimization test focused on MIR dump expectations for compiler transformation behavior. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives. Source comments identify the local concern as: ! Tests that coroutines that cannot return or unwind don't have unnecessary ! panic branches.

## Important APIs/Data Structures
- Defined items: struct `HasDrop`; `impl Drop for HasDrop`.
- Function surface: `drop`, `callee`, `main`.
- Type and value anchors: `HasDrop`.

## Control Flow
- Entry and helper functions: `drop`, `callee`, `main`.
- Notable call-like expressions or macro invocations include `feature`.

## Dependencies
- Unstable features enabled: `coroutines, coroutine_trait, stmt_expr_attributes`.

## Integration Points
- compile-flags: compile-flags: -C panic=abort
- EMIT_MIR targets: // EMIT_MIR coroutine_tiny.main-{closure#0}.coroutine_resume.0.mir
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.
- Panic strategy or unwind behavior is part of the observable signal; build flags and target support matter.

## Test/Build Signals
- Compiletest directives present: skip-filecheck; compile-flags: -C panic=abort; no-prefer-dynamic.
- MIR dump expectations present (1 `EMIT_MIR` lines).
