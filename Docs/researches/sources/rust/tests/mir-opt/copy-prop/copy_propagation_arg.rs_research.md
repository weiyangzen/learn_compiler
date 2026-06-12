# Research: sources/rust/tests/mir-opt/copy-prop/copy_propagation_arg.rs

## Purpose
This standalone test crate is a MIR optimization test focused on copy propagation and storage/debuginfo preservation in MIR. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives. Source comments identify the local concern as: Check that CopyProp does not propagate an assignment to a function argument (doing so can break usages of the original argument value)

## Important APIs/Data Structures
- Defined items: function `dummy`; function `foo`; function `bar`; function `baz`; function `arg_src`; function `main`.
- Function surface: `dummy`, `foo`, `bar`, `baz`, `arg_src`, `main`.
- Type and value anchors: None visible in this file.

## Control Flow
- Entry and helper functions: `dummy`, `foo`, `bar`, `baz`, `arg_src`, `main`.

## Dependencies
- No explicit external dependency is visible; the file depends mainly on the Rust standard/prelude surface and compiletest harness directives.

## Integration Points
- test-mir-pass: test-mir-pass: CopyProp
- EMIT_MIR targets: // EMIT_MIR_FOR_EACH_PANIC_STRATEGY; // EMIT_MIR copy_propagation_arg.foo.CopyProp.diff; // EMIT_MIR copy_propagation_arg.bar.CopyProp.diff; // EMIT_MIR copy_propagation_arg.baz.CopyProp.diff; // EMIT_MIR copy_propagation_arg.arg_src.CopyProp.diff
- FileCheck-style assertions: 20 lines
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.

## Test/Build Signals
- Compiletest directives present: test-mir-pass: CopyProp.
- MIR dump expectations present (5 `EMIT_MIR` lines).
- Embedded diagnostic/FileCheck expectations present (20 assertion/comment lines).
