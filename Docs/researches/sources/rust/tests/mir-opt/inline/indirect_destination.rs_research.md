# Research: sources/rust/tests/mir-opt/inline/indirect_destination.rs

## Purpose
This Rust compiler test exercises MIR inlining behavior and call-site rewriting for `indirect destination` and records the source-level scenario that should continue to compile or optimize consistently.
The file has 42 source line(s), with about 24 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `f`, `g`; macros/calls of interest `mir`.
- No named data structures are central; the test relies mostly on functions, locals, operands, and compiler test directives.
- Language gates are part of the API surface under test: `custom_mir`, `core_intrinsics`.

## Control Flow
The source creates for loop so that MIR construction and later passes expose the targeted behavior.
Representative assertions: `CHECK-LABEL: fn f(`; `CHECK:      bb1: {`; `CHECK-NEXT:   StorageLive([[A:.*]]);`; `CHECK-NEXT:   [[A]] = &mut (*_1);`; `CHECK-NEXT:   StorageLive([[B:.*]]);`; plus 6 more.

## Dependencies
- import statements: `use core::intrinsics::mir::*`.
- feature gates: `custom_mir`, `core_intrinsics`.
- platform/test constraints: `needs-unwind`.

## Integration Points
- Integrated with rustc compiletest `mir-opt`; `EMIT_MIR` comments select the MIR bodies and passes whose output is diffed.
- Pass focus: `test-mir-pass: Inline`.

## Risks
- storage-live/dead placement is sensitive to local lifetime analysis.
- Because expectations are textual MIR checks, harmless changes in temporary naming, pass scheduling, or block layout can require coordinated baseline updates.

## Test/Build Signals
- 3 compiletest directive(s), including `test-mir-pass: Inline`, `edition: 2021`, `needs-unwind`.
- 11 `CHECK` assertion(s) pin important labels, instructions, or absences in generated output.
- Builds as a library-style test, so exported items may exist only to make MIR bodies available.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
