# Research: sources/rust/tests/mir-opt/build_correct_coerce.rs

## Purpose
This standalone test crate is a MIR optimization test focused on MIR dump expectations for compiler transformation behavior. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives. Source comments identify the local concern as: Validate that we record the target for the `as` coercion as `for<'a> fn(&'a (), &'a ())`, and not `for<'a, 'b>(&'a (), &'b ())`. We previously did the latter due to a bug in the code that records adjustments in HIR typeck.

## Important APIs/Data Structures
- Defined items: function `foo`; function `main`.
- Function surface: `foo`, `main`.
- Type and value anchors: None visible in this file.

## Control Flow
- Entry and helper functions: `foo`, `main`.
- Notable call-like expressions or macro invocations include `a`, `b`.

## Dependencies
- No explicit external dependency is visible; the file depends mainly on the Rust standard/prelude surface and compiletest harness directives.

## Integration Points
- EMIT_MIR targets: // EMIT_MIR build_correct_coerce.main.built.after.mir
- FileCheck-style assertions: 3 lines
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.

## Test/Build Signals
- MIR dump expectations present (1 `EMIT_MIR` lines).
- Embedded diagnostic/FileCheck expectations present (3 assertion/comment lines).
