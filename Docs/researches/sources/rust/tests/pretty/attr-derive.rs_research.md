# Research: sources/rust/tests/pretty/attr-derive.rs

## Purpose
This pretty-printer test exercises `attr derive` syntax and checks that rustc prints the expanded source in a stable form.
The file has 32 source line(s), with about 20 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `main`.
- structs `X`, `Y`, `WithRef`; enums `Enum`.

## Control Flow
Control flow is intentionally small and mostly straight-line, making the expected MIR or pretty output attributable to the focused construct.

## Dependencies
- import statements: `extern crate derive_foo`.

## Integration Points
- Integrated with rustc pretty-print tests; `pretty-mode`/`pp-exact` directives compare normalized printed output.

## Risks
- pretty-printer normalization can alter whitespace or token ordering without semantic changes.

## Test/Build Signals
- 2 compiletest directive(s), including `proc-macro: derive-foo.rs`, `pp-exact`.
- Contains a `main` entry point for compiletest execution or reachability of helper functions.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
