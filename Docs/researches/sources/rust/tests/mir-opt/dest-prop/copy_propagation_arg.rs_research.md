# Research: sources/rust/tests/mir-opt/dest-prop/copy_propagation_arg.rs

## Purpose
This standalone test crate is a MIR optimization test focused on destination propagation in MIR. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives. Source comments identify the local concern as: Check that DestinationPropagation does not propagate an assignment to a function argument (doing so can break usages of the original argument value)

## Important APIs/Data Structures
- Defined items: function `dummy`; function `foo`; function `bar`; function `baz`; function `arg_src`; function `main`.
- Function surface: `dummy`, `foo`, `bar`, `baz`, `arg_src`, `main`.
- Type and value anchors: None visible in this file.

## Control Flow
- Entry and helper functions: `dummy`, `foo`, `bar`, `baz`, `arg_src`, `main`.

## Dependencies
- No explicit external dependency is visible; the file depends mainly on the Rust standard/prelude surface and compiletest harness directives.

## Integration Points
- test-mir-pass: test-mir-pass: DestinationPropagation
- EMIT_MIR targets: // EMIT_MIR_FOR_EACH_PANIC_STRATEGY; // EMIT_MIR copy_propagation_arg.foo.DestinationPropagation.diff; // EMIT_MIR copy_propagation_arg.bar.DestinationPropagation.diff; // EMIT_MIR copy_propagation_arg.baz.DestinationPropagation.diff; // EMIT_MIR copy_propagation_arg.arg_src.DestinationPropagation.diff
- FileCheck-style assertions: 17 lines
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.

## Test/Build Signals
- Compiletest directives present: test-mir-pass: DestinationPropagation.
- MIR dump expectations present (5 `EMIT_MIR` lines).
- Embedded diagnostic/FileCheck expectations present (17 assertion/comment lines).
