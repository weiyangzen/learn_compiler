# Research: sources/rust/tests/mir-opt/instsimplify/aggregate_array.rs

## Purpose
This MIR test exercises MIR instruction simplification for `aggregate array` and anchors expected MIR changes through 5 emitted MIR target(s).
The file has 56 source line(s), with about 28 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `literals`, `const_items`, `strs`, `local`, `equal_referents`.
- No named data structures are central; the test relies mostly on functions, locals, operands, and compiler test directives.

## Control Flow
Control flow is primarily straight-line calls among 5 functions, designed to make the optimizer transformation easy to isolate.
Representative emitted targets: `EMIT_MIR aggregate_array.literals.InstSimplify-after-simplifycfg.diff`; `EMIT_MIR aggregate_array.const_items.InstSimplify-after-simplifycfg.diff`; `EMIT_MIR aggregate_array.strs.InstSimplify-after-simplifycfg.diff`; `EMIT_MIR aggregate_array.local.InstSimplify-after-simplifycfg.diff`; `EMIT_MIR aggregate_array.equal_referents.InstSimplify-after-simplifycfg.diff`.
Representative assertions: `CHECK-LABEL: fn literals(`; `CHECK: _0 = [const 0_u8; 5];`; `CHECK-LABEL: fn const_items(`; `CHECK: _0 = [const const_items::A; 5];`; `CHECK-LABEL: fn strs(`; plus 5 more.

## Dependencies
- depends only on the Rust standard/prelude surface plus the compiletest harness directives in the file.

## Integration Points
- Integrated with rustc compiletest `mir-opt`; `EMIT_MIR` comments select the MIR bodies and passes whose output is diffed.
- Pass focus: `test-mir-pass: InstSimplify-after-simplifycfg`.

## Risks
- Because expectations are textual MIR checks, harmless changes in temporary naming, pass scheduling, or block layout can require coordinated baseline updates.

## Test/Build Signals
- 1 compiletest directive(s), including `test-mir-pass: InstSimplify-after-simplifycfg`.
- 5 `EMIT_MIR` target(s) define the expected compiler-output comparisons.
- 10 `CHECK` assertion(s) pin important labels, instructions, or absences in generated output.
- Builds as a library-style test, so exported items may exist only to make MIR bodies available.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
