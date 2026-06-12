# Research: sources/rust/tests/mir-opt/dest-prop/dead_stores_better.rs

## Purpose
This standalone test crate is a MIR optimization test focused on destination propagation in MIR. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives. Source comments identify the local concern as: This is a copy of the `dead_stores_79191` test, except that we turn on DSE. This demonstrates that that pass enables this one to do more optimizations.

## Important APIs/Data Structures
- Defined items: function `id`; function `f`; function `main`.
- Function surface: `id`, `f`, `main`.
- Type and value anchors: None visible in this file.

## Control Flow
- Entry and helper functions: `id`, `f`, `main`.

## Dependencies
- No explicit external dependency is visible; the file depends mainly on the Rust standard/prelude surface and compiletest harness directives.

## Integration Points
- compile-flags: compile-flags: -Zmir-enable-passes=+DeadStoreElimination
- test-mir-pass: test-mir-pass: DestinationPropagation
- EMIT_MIR targets: // EMIT_MIR_FOR_EACH_PANIC_STRATEGY; // EMIT_MIR dead_stores_better.f.DestinationPropagation.after.mir
- FileCheck-style assertions: 7 lines
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.

## Test/Build Signals
- Compiletest directives present: test-mir-pass: DestinationPropagation; compile-flags: -Zmir-enable-passes=+DeadStoreElimination.
- MIR dump expectations present (2 `EMIT_MIR` lines).
- Embedded diagnostic/FileCheck expectations present (7 assertion/comment lines).
