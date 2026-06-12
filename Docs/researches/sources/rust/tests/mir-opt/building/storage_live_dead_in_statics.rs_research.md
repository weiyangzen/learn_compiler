# Research: sources/rust/tests/mir-opt/building/storage_live_dead_in_statics.rs

## Purpose
This standalone test crate is a MIR optimization test focused on MIR construction for language lowering cases. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives. Source comments identify the local concern as: Check that when we compile the static `XXX` into MIR, we do not generate `StorageStart` or `StorageEnd` statements.

## Important APIs/Data Structures
- Defined items: struct `Foo`; static `XXX`.
- Function surface: `main`.
- Type and value anchors: `Foo`, `XXX`.

## Control Flow
- Entry and helper functions: `main`.
- Notable call-like expressions or macro invocations include `derive`.

## Dependencies
- No explicit external dependency is visible; the file depends mainly on the Rust standard/prelude surface and compiletest harness directives.

## Integration Points
- compile-flags: compile-flags: -Zmir-opt-level=0
- EMIT_MIR targets: // EMIT_MIR storage_live_dead_in_statics.XXX.built.after.mir
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.

## Test/Build Signals
- Compiletest directives present: compile-flags: -Zmir-opt-level=0; skip-filecheck.
- MIR dump expectations present (1 `EMIT_MIR` lines).
