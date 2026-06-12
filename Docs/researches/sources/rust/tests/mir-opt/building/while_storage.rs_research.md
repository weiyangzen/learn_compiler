# Research: sources/rust/tests/mir-opt/building/while_storage.rs

## Purpose
This standalone test crate is a MIR optimization test focused on MIR construction for language lowering cases. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives. Source comments identify the local concern as: Test that we correctly generate StorageDead statements for while loop conditions on all branches

## Important APIs/Data Structures
- Defined items: function `get_bool`; function `while_loop`; function `main`.
- Function surface: `get_bool`, `while_loop`, `main`.
- Type and value anchors: None visible in this file.

## Control Flow
- Entry and helper functions: `get_bool`, `while_loop`, `main`.
- Notable call-like expressions or macro invocations include `StorageLive`, `switchInt`, `StorageDead`.

## Dependencies
- No explicit external dependency is visible; the file depends mainly on the Rust standard/prelude surface and compiletest harness directives.

## Integration Points
- compile-flags: compile-flags: -Zmir-opt-level=0
- EMIT_MIR targets: // EMIT_MIR_FOR_EACH_PANIC_STRATEGY; // EMIT_MIR while_storage.while_loop.runtime-optimized.after.mir
- FileCheck-style assertions: 38 lines
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.

## Test/Build Signals
- Compiletest directives present: compile-flags: -Zmir-opt-level=0.
- MIR dump expectations present (2 `EMIT_MIR` lines).
- Embedded diagnostic/FileCheck expectations present (38 assertion/comment lines).
