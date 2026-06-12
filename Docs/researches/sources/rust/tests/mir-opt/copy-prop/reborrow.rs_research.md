# Research: sources/rust/tests/mir-opt/copy-prop/reborrow.rs

## Purpose
This standalone test crate is a MIR optimization test focused on copy propagation and storage/debuginfo preservation in MIR. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives. Source comments identify the local concern as: Check that CopyProp considers reborrows as not mutating the pointer.

## Important APIs/Data Structures
- Defined items: function `opaque`; function `remut`; function `reraw`; function `miraw`; function `demiraw`; function `main`.
- Function surface: `opaque`, `remut`, `reraw`, `miraw`, `demiraw`, `main`.
- Type and value anchors: None visible in this file.

## Control Flow
- Entry and helper functions: `opaque`, `remut`, `reraw`, `miraw`, `demiraw`, `main`.
- Notable call-like expressions or macro invocations include `inline`.

## Dependencies
- No explicit external dependency is visible; the file depends mainly on the Rust standard/prelude surface and compiletest harness directives.

## Integration Points
- test-mir-pass: test-mir-pass: CopyProp
- EMIT_MIR targets: // EMIT_MIR_FOR_EACH_PANIC_STRATEGY; // EMIT_MIR reborrow.remut.CopyProp.diff; // EMIT_MIR reborrow.reraw.CopyProp.diff; // EMIT_MIR reborrow.miraw.CopyProp.diff; // EMIT_MIR reborrow.demiraw.CopyProp.diff
- FileCheck-style assertions: 12 lines
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.
- The file contains unsafe operations or attributes, so edits must preserve the exact operation being tested rather than merely compiling successfully.

## Test/Build Signals
- Compiletest directives present: test-mir-pass: CopyProp.
- MIR dump expectations present (5 `EMIT_MIR` lines).
- Embedded diagnostic/FileCheck expectations present (12 assertion/comment lines).
