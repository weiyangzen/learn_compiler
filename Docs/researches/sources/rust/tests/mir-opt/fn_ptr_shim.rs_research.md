# Research: sources/rust/tests/mir-opt/fn_ptr_shim.rs

## Purpose
This standalone test crate is a MIR optimization test focused on MIR dump expectations for compiler transformation behavior. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives. Source comments identify the local concern as: Tests that the `<fn() as Fn>` shim does not create a `Call` terminator with a `Self` callee (as only `FnDef` and `FnPtr` callees are allowed in MIR).

## Important APIs/Data Structures
- Defined items: function `main`; function `noop`; function `call`.
- Function surface: `main`, `noop`, `call`.
- Type and value anchors: None visible in this file.

## Control Flow
- Entry and helper functions: `main`, `noop`, `call`.
- Notable call-like expressions or macro invocations include `Fn`, `f`.

## Dependencies
- No explicit external dependency is visible; the file depends mainly on the Rust standard/prelude surface and compiletest harness directives.

## Integration Points
- compile-flags: compile-flags: -Zmir-opt-level=0
- EMIT_MIR targets: // EMIT_MIR core.ops-function-Fn-call.AddMovesForPackedDrops.before.mir
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.

## Test/Build Signals
- Compiletest directives present: skip-filecheck; compile-flags: -Zmir-opt-level=0.
- MIR dump expectations present (1 `EMIT_MIR` lines).
