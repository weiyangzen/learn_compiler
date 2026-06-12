# Research: sources/rust/tests/mir-opt/building/async_await.rs

## Purpose
This standalone test crate is a MIR optimization test focused on MIR construction for language lowering cases. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives. Source comments identify the local concern as: This test makes sure that the coroutine MIR pass eliminates all calls to `get_context`, and that the MIR argument type for an async fn and all locals related to `yield` are `&mut Context`, and its return type is `Poll`.

## Important APIs/Data Structures
- Defined items: type alias `for`; type alias `is`.
- Function surface: `and`, `a`, `b`.
- Type and value anchors: `for`, `is`.

## Control Flow
- Entry and helper functions: `and`, `a`, `b`.

## Dependencies
- Crate attributes include `crate_type = "lib"`.

## Integration Points
- compile-flags: compile-flags: -Zmir-opt-level=0 -C panic=abort
- edition: edition:2018
- EMIT_MIR targets: // EMIT_MIR async_await.a-{closure#0}.coroutine_resume.0.mir; // EMIT_MIR async_await.b-{closure#0}.coroutine_resume.0.mir
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.
- Panic strategy or unwind behavior is part of the observable signal; build flags and target support matter.

## Test/Build Signals
- Compiletest directives present: skip-filecheck; edition:2018; compile-flags: -Zmir-opt-level=0 -C panic=abort.
- MIR dump expectations present (2 `EMIT_MIR` lines).
