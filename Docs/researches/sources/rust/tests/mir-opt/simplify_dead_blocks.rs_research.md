# Research: sources/rust/tests/mir-opt/simplify_dead_blocks.rs

## Purpose
This MIR test exercises MIR optimization regression behavior around simplify dead blocks for `simplify dead blocks` and anchors expected MIR changes through 1 emitted MIR target(s).
The file has 52 source line(s), with about 31 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `assert_nonzero_nonmax`; macros/calls of interest `mir`.
- No named data structures are central; the test relies mostly on functions, locals, operands, and compiler test directives.
- Language gates are part of the API surface under test: `custom_mir`, `core_intrinsics`.

## Control Flow
The source creates match dispatch, unsafe block or unsafe item so that MIR construction and later passes expose the targeted behavior.
Representative emitted targets: `EMIT_MIR simplify_dead_blocks.assert_nonzero_nonmax.SimplifyCfg-after-unreachable-enum-branching.diff`.
Representative assertions: `CHECK-LABEL: fn assert_nonzero_nonmax(`; `CHECK: bb0: {`; `CHECK-NEXT: switchInt(copy {{_[0-9]+}}) -> [0: [[unreachable:bb.*]], 1: [[retblock2:bb.*]], 255: [[unreachable:bb.*]], otherwise: [[retblock:bb.*]]];`; `CHECK-NEXT: }`; `CHECK-NOT: _0 = const 1_u8;`; plus 11 more.

## Dependencies
- import statements: `use std::intrinsics::mir::*`.
- feature gates: `custom_mir`, `core_intrinsics`.

## Integration Points
- Integrated with rustc compiletest `mir-opt`; `EMIT_MIR` comments select the MIR bodies and passes whose output is diffed.
- Pass focus: `test-mir-pass: SimplifyCfg-after-unreachable-enum-branching`.

## Risks
- unsafe operations or unsafe function boundaries must preserve MIR semantics.
- Because expectations are textual MIR checks, harmless changes in temporary naming, pass scheduling, or block layout can require coordinated baseline updates.

## Test/Build Signals
- 1 compiletest directive(s), including `test-mir-pass: SimplifyCfg-after-unreachable-enum-branching`.
- 1 `EMIT_MIR` target(s) define the expected compiler-output comparisons.
- 16 `CHECK` assertion(s) pin important labels, instructions, or absences in generated output.
- Builds as a library-style test, so exported items may exist only to make MIR bodies available.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
