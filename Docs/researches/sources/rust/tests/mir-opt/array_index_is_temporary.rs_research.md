# Research: sources/rust/tests/mir-opt/array_index_is_temporary.rs

## Purpose
This standalone test crate is a MIR optimization test focused on MIR dump expectations for compiler transformation behavior. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives. Source comments identify the local concern as: Retagging (from Stacked Borrows) relies on the array index being a fresh temporary, so that side-effects cannot change it. Test that this is indeed the case.

## Important APIs/Data Structures
- Defined items: function `foo`; function `main`.
- Function surface: `foo`, `main`.
- Type and value anchors: None visible in this file.

## Control Flow
- Entry and helper functions: `foo`, `main`.
- Notable call-like expressions or macro invocations include `Retagging`.

## Dependencies
- No explicit external dependency is visible; the file depends mainly on the Rust standard/prelude surface and compiletest harness directives.

## Integration Points
- test-mir-pass: test-mir-pass: SimplifyCfg-pre-optimizations
- EMIT_MIR targets: // EMIT_MIR_FOR_EACH_PANIC_STRATEGY; // EMIT_MIR array_index_is_temporary.main.SimplifyCfg-pre-optimizations.after.mir
- FileCheck-style assertions: 6 lines
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.
- The file contains unsafe operations or attributes, so edits must preserve the exact operation being tested rather than merely compiling successfully.

## Test/Build Signals
- Compiletest directives present: test-mir-pass: SimplifyCfg-pre-optimizations.
- MIR dump expectations present (2 `EMIT_MIR` lines).
- Embedded diagnostic/FileCheck expectations present (6 assertion/comment lines).
