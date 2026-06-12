# Research: sources/rust/tests/mir-opt/building/coroutine.rs

## Purpose
This standalone test crate is a MIR optimization test focused on MIR construction for language lowering cases. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives.

## Important APIs/Data Structures
- Defined items: function `main`.
- Function surface: `main`.
- Type and value anchors: None visible in this file.

## Control Flow
- Entry and helper functions: `main`.
- Notable call-like expressions or macro invocations include `feature`, `yield`, `clone`, `caller`.

## Dependencies
- `use` imports: `std::ops::{Coroutine, CoroutineState}`; `std::panic::Location`; `std::pin::Pin`.
- Unstable features enabled: `stmt_expr_attributes`; `closure_track_caller`; `coroutine_trait`; `coroutines`.

## Integration Points
- compile-flags: compile-flags: -Zmir-opt-level=0 -C panic=abort
- edition: edition:2024
- EMIT_MIR targets: // EMIT_MIR coroutine.main-{closure#0}.StateTransform.after.mir; // EMIT_MIR coroutine.main-{closure#1}.StateTransform.after.mir
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.
- Panic strategy or unwind behavior is part of the observable signal; build flags and target support matter.

## Test/Build Signals
- Compiletest directives present: skip-filecheck; edition:2024; compile-flags: -Zmir-opt-level=0 -C panic=abort.
- MIR dump expectations present (2 `EMIT_MIR` lines).
