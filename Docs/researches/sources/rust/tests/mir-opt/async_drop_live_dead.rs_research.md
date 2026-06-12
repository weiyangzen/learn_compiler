# Research: sources/rust/tests/mir-opt/async_drop_live_dead.rs

## Purpose
This standalone test crate is a MIR optimization test focused on MIR dump expectations for compiler transformation behavior. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives.

## Important APIs/Data Structures
- Defined items: function `a`; function `main`.
- Function surface: `a`, `main`.
- Type and value anchors: None visible in this file.

## Control Flow
- Entry and helper functions: `a`, `main`.
- Notable call-like expressions or macro invocations include `feature`, `allow`.

## Dependencies
- Unstable features enabled: `async_drop`.

## Integration Points
- edition: edition:2024
- EMIT_MIR targets: // EMIT_MIR_FOR_EACH_PANIC_STRATEGY; // EMIT_MIR async_drop_live_dead.a-{closure#0}.coroutine_drop_async.0.mir
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.

## Test/Build Signals
- Compiletest directives present: edition:2024; skip-filecheck.
- MIR dump expectations present (2 `EMIT_MIR` lines).
