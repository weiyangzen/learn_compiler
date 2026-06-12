# Research: sources/rust/tests/mir-opt/pre-codegen/issue_117368_print_invalid_constant.rs

## Purpose
This MIR test exercises runtime-optimized MIR before code generation for `issue 117368 print invalid constant` and anchors expected MIR changes through 3 emitted MIR target(s).
The file has 16 source line(s), with about 6 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `main`.
- No named data structures are central; the test relies mostly on functions, locals, operands, and compiler test directives.
- Language gates are part of the API surface under test: `allocator_api`.

## Control Flow
Control flow is intentionally small and mostly straight-line, making the expected MIR or pretty output attributable to the focused construct.
Representative emitted targets: `EMIT_MIR_FOR_EACH_BIT_WIDTH`; `EMIT_MIR_FOR_EACH_PANIC_STRATEGY`; `EMIT_MIR issue_117368_print_invalid_constant.main.GVN.diff`.
Representative assertions: `CHECK-LABEL: fn main(`; `CHECK: debug layout => const Layout`.

## Dependencies
- import statements: `use std::alloc::{Allocator, Global, Layout}`.
- feature gates: `allocator_api`.
- platform/test constraints: `needs-deterministic-layouts`.

## Integration Points
- Integrated with rustc compiletest `mir-opt`; `EMIT_MIR` comments select the MIR bodies and passes whose output is diffed.

## Risks
- Because expectations are textual MIR checks, harmless changes in temporary naming, pass scheduling, or block layout can require coordinated baseline updates.

## Test/Build Signals
- 1 compiletest directive(s), including `needs-deterministic-layouts`.
- 3 `EMIT_MIR` target(s) define the expected compiler-output comparisons.
- 2 `CHECK` assertion(s) pin important labels, instructions, or absences in generated output.
- Contains a `main` entry point for compiletest execution or reachability of helper functions.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
