# Research: sources/rust/tests/pretty/async.rs

## Purpose
This pretty-printer test exercises `async` syntax and checks that rustc prints the expanded source in a stable form.
The file has 9 source line(s), with about 5 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `f`.
- No named data structures are central; the test relies mostly on functions, locals, operands, and compiler test directives.

## Control Flow
The source creates async await point, async state machine so that MIR construction and later passes expose the targeted behavior.

## Dependencies
- depends only on the Rust standard/prelude surface plus the compiletest harness directives in the file.

## Integration Points
- Integrated with rustc pretty-print tests; `pretty-mode`/`pp-exact` directives compare normalized printed output.

## Risks
- pretty-printer normalization can alter whitespace or token ordering without semantic changes.

## Test/Build Signals
- 3 compiletest directive(s), including `pp-exact`, `pretty-compare-only`, `edition:2021`.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
