# Research: sources/rust/tests/mir-opt/copy-prop/cycle.rs

## Purpose
This standalone test crate is a MIR optimization test focused on copy propagation and storage/debuginfo preservation in MIR. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives. Source comments identify the local concern as: ! Tests that cyclic assignments don't hang CopyProp, and result in reasonable code.

## Important APIs/Data Structures
- Defined items: function `val`; function `main`.
- Function surface: `val`, `main`.
- Type and value anchors: None visible in this file.

## Control Flow
- Entry and helper functions: `val`, `main`.
- Notable call-like expressions or macro invocations include `StorageLive`, `StorageDead`.

## Dependencies
- No explicit external dependency is visible; the file depends mainly on the Rust standard/prelude surface and compiletest harness directives.

## Integration Points
- test-mir-pass: test-mir-pass: CopyProp
- EMIT_MIR targets: // EMIT_MIR_FOR_EACH_PANIC_STRATEGY; // EMIT_MIR cycle.main.CopyProp.diff
- FileCheck-style assertions: 13 lines
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.

## Test/Build Signals
- Compiletest directives present: test-mir-pass: CopyProp.
- MIR dump expectations present (2 `EMIT_MIR` lines).
- Embedded diagnostic/FileCheck expectations present (13 assertion/comment lines).
