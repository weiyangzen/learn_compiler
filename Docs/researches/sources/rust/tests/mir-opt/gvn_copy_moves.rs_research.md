# Research: sources/rust/tests/mir-opt/gvn_copy_moves.rs

## Purpose
This MIR test exercises global value numbering and copy/value reuse in MIR for `gvn copy moves` and anchors expected MIR changes through 1 emitted MIR target(s).
The file has 46 source line(s), with about 31 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `fn0`, `fn1`, `main`; macros/calls of interest `mir`.
- No named data structures are central; the test relies mostly on functions, locals, operands, and compiler test directives.
- Language gates are part of the API surface under test: `custom_mir`, `core_intrinsics`.

## Control Flow
Control flow is primarily straight-line calls among 3 functions, designed to make the optimizer transformation easy to isolate.
Representative emitted targets: `EMIT_MIR gvn_copy_moves.fn0.GVN.diff`.
Representative assertions: `CHECK-LABEL: fn fn0(`; `CHECK: bb0: {`; `CHECK-NEXT: _1 = const 1_usize;`; `CHECK-NEXT: _2 = [const 42_u128; 6];`; `CHECK-NEXT: _2[1 of 2] = const 1_u128;`; plus 3 more.

## Dependencies
- import statements: `extern crate core`, `use core::intrinsics::mir::*`.
- feature gates: `custom_mir`, `core_intrinsics`.

## Integration Points
- Integrated with rustc compiletest `mir-opt`; `EMIT_MIR` comments select the MIR bodies and passes whose output is diffed.
- Pass focus: `test-mir-pass: GVN`.

## Risks
- Because expectations are textual MIR checks, harmless changes in temporary naming, pass scheduling, or block layout can require coordinated baseline updates.

## Test/Build Signals
- 1 compiletest directive(s), including `test-mir-pass: GVN`.
- 1 `EMIT_MIR` target(s) define the expected compiler-output comparisons.
- 8 `CHECK` assertion(s) pin important labels, instructions, or absences in generated output.
- Contains a `main` entry point for compiletest execution or reachability of helper functions.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
