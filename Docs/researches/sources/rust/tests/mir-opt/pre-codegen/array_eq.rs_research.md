# Research: sources/rust/tests/mir-opt/pre-codegen/array_eq.rs

## Purpose
This MIR test exercises runtime-optimized MIR before code generation for `array eq` and anchors expected MIR changes through 4 emitted MIR target(s).
The file has 29 source line(s), with about 10 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `eq_odd_length`, `eq_ipv4`, `eq_ipv6`.
- No named data structures are central; the test relies mostly on functions, locals, operands, and compiler test directives.

## Control Flow
The source creates unsafe block or unsafe item so that MIR construction and later passes expose the targeted behavior.
Representative emitted targets: `EMIT_MIR_FOR_EACH_PANIC_STRATEGY`; `EMIT_MIR array_eq.eq_odd_length.runtime-optimized.after.mir`; `EMIT_MIR array_eq.eq_ipv4.runtime-optimized.after.mir`; `EMIT_MIR array_eq.eq_ipv6.runtime-optimized.after.mir`.
Representative assertions: `CHECK-LABEL: fn eq_odd_length(_1: &[u8; 3], _2: &[u8; 3]) -> bool`; `CHECK: _0 = raw_eq::<[u8; 3]>(move _1, move _2)`; `CHECK-LABEL: fn eq_ipv4(_1: &[u8; 4], _2: &[u8; 4]) -> bool`; `CHECK: [[A:_.+]] = copy (*_1) as u32 (Transmute);`; `CHECK: [[B:_.+]] = copy (*_2) as u32 (Transmute);`; plus 5 more.

## Dependencies
- compile flags: `compile-flags: -O -Zmir-opt-level=2`.

## Integration Points
- Integrated with rustc compiletest `mir-opt`; `EMIT_MIR` comments select the MIR bodies and passes whose output is diffed.
- The emitted target is runtime-optimized MIR, so it validates the composed optimization pipeline rather than one isolated pass.

## Risks
- unsafe operations or unsafe function boundaries must preserve MIR semantics.
- transmute-based expectations are sensitive to layout and validity rules.
- generic substitution and monomorphization can change MIR shape.
- Because expectations are textual MIR checks, harmless changes in temporary naming, pass scheduling, or block layout can require coordinated baseline updates.

## Test/Build Signals
- 1 compiletest directive(s), including `compile-flags: -O -Zmir-opt-level=2`.
- 4 `EMIT_MIR` target(s) define the expected compiler-output comparisons.
- 10 `CHECK` assertion(s) pin important labels, instructions, or absences in generated output.
- Builds as a library-style test, so exported items may exist only to make MIR bodies available.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
