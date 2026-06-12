# Research: sources/rust/tests/mir-opt/dont_inline_type_id.rs

## Purpose
This standalone test crate is a MIR optimization test focused on MIR dump expectations for compiler transformation behavior. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives.

## Important APIs/Data Structures
- Defined items: struct `A`.
- Function surface: `call`.
- Type and value anchors: `A`.

## Control Flow
- Entry and helper functions: `call`.
- Notable call-like expressions or macro invocations include `type_id`.

## Dependencies
- `use` imports: `std::any::{Any, TypeId}`.

## Integration Points
- compile-flags: compile-flags: --crate-type=lib -C panic=abort
- test-mir-pass: test-mir-pass: Inline
- EMIT_MIR targets: // EMIT_MIR dont_inline_type_id.call.Inline.diff
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.
- Panic strategy or unwind behavior is part of the observable signal; build flags and target support matter.

## Test/Build Signals
- Compiletest directives present: skip-filecheck; test-mir-pass: Inline; compile-flags: --crate-type=lib -C panic=abort.
- MIR dump expectations present (1 `EMIT_MIR` lines).
