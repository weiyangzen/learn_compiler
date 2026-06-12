# Research: sources/rust/tests/mir-opt/const_allocation3.rs

## Purpose
This standalone test crate is a MIR optimization test focused on MIR dump expectations for compiler transformation behavior. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives.

## Important APIs/Data Structures
- Defined items: struct `Packed`; static `FOO`.
- Function surface: `main`.
- Type and value anchors: `Packed`, `FOO`.

## Control Flow
- Entry and helper functions: `main`.
- Notable call-like expressions or macro invocations include `repr`.

## Dependencies
- No explicit external dependency is visible; the file depends mainly on the Rust standard/prelude surface and compiletest harness directives.

## Integration Points
- test-mir-pass: test-mir-pass: GVN
- ignore: ignore-endian-big
- EMIT_MIR targets: // EMIT_MIR_FOR_EACH_BIT_WIDTH; // EMIT_MIR const_allocation3.main.GVN.after.mir
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.

## Test/Build Signals
- Compiletest directives present: skip-filecheck; test-mir-pass: GVN; ignore-endian-big.
- MIR dump expectations present (2 `EMIT_MIR` lines).
