# Research: sources/rust/tests/mir-opt/remove_zsts.rs

## Purpose
This MIR test exercises MIR optimization regression behavior around remove zsts for `remove zsts` and anchors expected MIR changes through 2 emitted MIR target(s).
The file has 30 source line(s), with about 15 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `get_union`, `remove_generic_array`, `main`.
- No named data structures are central; the test relies mostly on functions, locals, operands, and compiler test directives.

## Control Flow
Control flow is primarily straight-line calls among 3 functions, designed to make the optimizer transformation easy to isolate.
Representative emitted targets: `EMIT_MIR remove_zsts.get_union.RemoveZsts.diff`; `EMIT_MIR remove_zsts.remove_generic_array.RemoveZsts.diff`.
Representative assertions: `CHECK-LABEL: fn get_union`; `CHECK: _0 = Foo { x: const () };`; `CHECK-LABEL: fn remove_generic_array`; `CHECK: debug a => const ZeroSized: [T; 0];`; `CHECK: debug b => const ZeroSized: [T; 0];`; plus 2 more.

## Dependencies
- depends only on the Rust standard/prelude surface plus the compiletest harness directives in the file.

## Integration Points
- Integrated with rustc compiletest `mir-opt`; `EMIT_MIR` comments select the MIR bodies and passes whose output is diffed.
- Pass focus: `test-mir-pass: RemoveZsts`.

## Risks
- generic substitution and monomorphization can change MIR shape.
- Because expectations are textual MIR checks, harmless changes in temporary naming, pass scheduling, or block layout can require coordinated baseline updates.

## Test/Build Signals
- 1 compiletest directive(s), including `test-mir-pass: RemoveZsts`.
- 2 `EMIT_MIR` target(s) define the expected compiler-output comparisons.
- 7 `CHECK` assertion(s) pin important labels, instructions, or absences in generated output.
- Contains a `main` entry point for compiletest execution or reachability of helper functions.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
