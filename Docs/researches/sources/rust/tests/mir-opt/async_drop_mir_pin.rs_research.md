# Research: sources/rust/tests/mir-opt/async_drop_mir_pin.rs

## Purpose
This standalone test crate is a MIR optimization test focused on MIR dump expectations for compiler transformation behavior. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives.

## Important APIs/Data Structures
- Defined items: struct `Foo`; `impl Foo`; `impl Drop for Foo`; `impl AsyncDrop for Foo`.
- Function surface: `new`, `drop`, `main`, `bar`.
- Type and value anchors: `Foo`.

## Control Flow
- Entry and helper functions: `new`, `drop`, `main`, `bar`.
- Notable call-like expressions or macro invocations include `feature`, `allow`.

## Dependencies
- `use` imports: `std::future::AsyncDrop`; `std::pin::Pin`.
- Unstable features enabled: `async_drop`.

## Integration Points
- test-mir-pass: test-mir-pass: MentionedItems
- edition: edition: 2024
- EMIT_MIR targets: // EMIT_MIR core.future-async_drop-async_drop_in_place-{closure#0}.[Foo;1].MentionedItems.after.mir
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.

## Test/Build Signals
- Compiletest directives present: edition: 2024; test-mir-pass: MentionedItems; skip-filecheck.
- MIR dump expectations present (1 `EMIT_MIR` lines).
