# Research: sources/rust/tests/mir-opt/const_prop/aggregate.rs

## Purpose
This standalone test crate is a MIR optimization test focused on constant propagation in MIR. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives. Source comments identify the local concern as: Verify that we still propagate if part of the aggregate is not known.

## Important APIs/Data Structures
- Defined items: function `main`; function `foo`.
- Function surface: `main`, `foo`.
- Type and value anchors: None visible in this file.

## Control Flow
- Entry and helper functions: `main`, `foo`.
- Notable call-like expressions or macro invocations include `Add`.

## Dependencies
- No explicit external dependency is visible; the file depends mainly on the Rust standard/prelude surface and compiletest harness directives.

## Integration Points
- compile-flags: compile-flags: -O
- test-mir-pass: test-mir-pass: GVN
- EMIT_MIR targets: // EMIT_MIR_FOR_EACH_PANIC_STRATEGY; // EMIT_MIR aggregate.main.GVN.diff; // EMIT_MIR aggregate.foo.GVN.diff
- FileCheck-style assertions: 13 lines
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.

## Test/Build Signals
- Compiletest directives present: test-mir-pass: GVN; compile-flags: -O.
- MIR dump expectations present (3 `EMIT_MIR` lines).
- Embedded diagnostic/FileCheck expectations present (13 assertion/comment lines).
