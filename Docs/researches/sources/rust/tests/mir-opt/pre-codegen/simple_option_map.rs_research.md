# Research: sources/rust/tests/mir-opt/pre-codegen/simple_option_map.rs

## Purpose
This MIR test exercises runtime-optimized MIR before code generation for `simple option map` and anchors expected MIR changes through 2 emitted MIR target(s).
The file has 42 source line(s), with about 20 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `map`, `ezmap`, `map_via_question_mark`, `main`; macros/calls of interest `assert_eq`.
- No named data structures are central; the test relies mostly on functions, locals, operands, and compiler test directives.

## Control Flow
The source creates match dispatch, try/operator propagation so that MIR construction and later passes expose the targeted behavior.
Representative emitted targets: `EMIT_MIR simple_option_map.ezmap.runtime-optimized.after.mir`; `EMIT_MIR simple_option_map.map_via_question_mark.runtime-optimized.after.mir`.
Representative assertions: `CHECK-LABEL: fn ezmap`; `CHECK: [[INNER:_.+]] = copy ((_1 as Some).0: i32);`; `CHECK: [[SUCC:_.+]] = Add({{copy|move}} [[INNER]], const 1_i32);`; `CHECK: _0 = Option::<i32>::Some({{copy|move}} [[SUCC]]);`; `CHECK-LABEL: fn map_via_question_mark`; plus 5 more.

## Dependencies
- compile flags: `compile-flags: -O -C debuginfo=0 -Zmir-opt-level=2`.

## Integration Points
- Integrated with rustc compiletest `mir-opt`; `EMIT_MIR` comments select the MIR bodies and passes whose output is diffed.
- The emitted target is runtime-optimized MIR, so it validates the composed optimization pipeline rather than one isolated pass.

## Risks
- generic substitution and monomorphization can change MIR shape.
- Because expectations are textual MIR checks, harmless changes in temporary naming, pass scheduling, or block layout can require coordinated baseline updates.

## Test/Build Signals
- 1 compiletest directive(s), including `compile-flags: -O -C debuginfo=0 -Zmir-opt-level=2`.
- 2 `EMIT_MIR` target(s) define the expected compiler-output comparisons.
- 10 `CHECK` assertion(s) pin important labels, instructions, or absences in generated output.
- Contains a `main` entry point for compiletest execution or reachability of helper functions.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
