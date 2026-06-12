# Research: sources/rust/tests/mir-opt/inline/inline_compatibility.rs

## Purpose
This Rust compiler test exercises MIR inlining behavior and call-site rewriting for `inline compatibility` and records the source-level scenario that should continue to compile or optimize consistently.
The file has 77 source line(s), with about 43 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `sse2`, `nop`, `f0`, `f1`, `f2`, `sanitize_off`, `inlined_sanitize_off`, `not_inlined_sanitize_off`, `not_inlined_c_variadic`, `sum`.
- No named data structures are central; the test relies mostly on functions, locals, operands, and compiler test directives.
- Language gates are part of the API surface under test: `sanitize`.

## Control Flow
The source creates while loop, unsafe block or unsafe item so that MIR construction and later passes expose the targeted behavior.
Representative assertions: `CHECK-LABEL: fn f0()`; `CHECK:       bb0: {`; `CHECK-NEXT:  return;`; `CHECK-LABEL: fn f1()`; `CHECK:       bb0: {`; plus 14 more.

## Dependencies
- feature gates: `sanitize`.
- compile flags: `compile-flags: -Cpanic=abort`.
- platform/test constraints: `only-x86_64`, `ignore-backends: gcc`.

## Integration Points
- Integrated with rustc compiletest `mir-opt`; `EMIT_MIR` comments select the MIR bodies and passes whose output is diffed.

## Risks
- unsafe operations or unsafe function boundaries must preserve MIR semantics.
- storage-live/dead placement is sensitive to local lifetime analysis.
- Because expectations are textual MIR checks, harmless changes in temporary naming, pass scheduling, or block layout can require coordinated baseline updates.

## Test/Build Signals
- 3 compiletest directive(s), including `only-x86_64`, `compile-flags: -Cpanic=abort`, `ignore-backends: gcc`.
- 19 `CHECK` assertion(s) pin important labels, instructions, or absences in generated output.
- Builds as a library-style test, so exported items may exist only to make MIR bodies available.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
