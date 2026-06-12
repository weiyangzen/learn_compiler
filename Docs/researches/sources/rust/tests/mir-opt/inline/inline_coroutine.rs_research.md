# Research: sources/rust/tests/mir-opt/inline/inline_coroutine.rs

## Purpose
This MIR test exercises MIR inlining behavior and call-site rewriting for `inline coroutine` and anchors expected MIR changes through 2 emitted MIR target(s).
The file has 21 source line(s), with about 12 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `main`, `g`; impl blocks for `Coroutine<bool> `.
- No named data structures are central; the test relies mostly on functions, locals, operands, and compiler test directives.
- Language gates are part of the API surface under test: `coroutines`, `coroutine_trait`.

## Control Flow
The source creates conditional branch, coroutine yield so that MIR construction and later passes expose the targeted behavior.
Representative emitted targets: `EMIT_MIR_FOR_EACH_PANIC_STRATEGY`; `EMIT_MIR inline_coroutine.main.Inline.diff`.
Representative assertions: `CHECK-LABEL: fn main(`; `CHECK: (inlined g)`; `CHECK: (inlined g::{closure#0})`.

## Dependencies
- import statements: `use std::ops::Coroutine`, `use std::pin::Pin`.
- feature gates: `coroutines`, `coroutine_trait`.
- compile flags: `compile-flags: -Zinline-mir-hint-threshold=1000 -C debuginfo=full`.

## Integration Points
- Integrated with rustc compiletest `mir-opt`; `EMIT_MIR` comments select the MIR bodies and passes whose output is diffed.

## Risks
- Because expectations are textual MIR checks, harmless changes in temporary naming, pass scheduling, or block layout can require coordinated baseline updates.

## Test/Build Signals
- 1 compiletest directive(s), including `compile-flags: -Zinline-mir-hint-threshold=1000 -C debuginfo=full`.
- 2 `EMIT_MIR` target(s) define the expected compiler-output comparisons.
- 3 `CHECK` assertion(s) pin important labels, instructions, or absences in generated output.
- Contains a `main` entry point for compiletest execution or reachability of helper functions.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
