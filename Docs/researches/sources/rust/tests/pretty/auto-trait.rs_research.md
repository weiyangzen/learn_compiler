# Research: sources/rust/tests/pretty/auto-trait.rs

## Purpose
This pretty-printer test exercises `auto trait` syntax and checks that rustc prints the expanded source in a stable form.
The file has 9 source line(s), with about 4 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `main`.
- traits `MyTrait`, `UnsafeMyTrait`.
- Language gates are part of the API surface under test: `auto_traits`.

## Control Flow
The source creates unsafe block or unsafe item so that MIR construction and later passes expose the targeted behavior.

## Dependencies
- feature gates: `auto_traits`.

## Integration Points
- Integrated with rustc pretty-print tests; `pretty-mode`/`pp-exact` directives compare normalized printed output.

## Risks
- unsafe operations or unsafe function boundaries must preserve MIR semantics.
- pretty-printer normalization can alter whitespace or token ordering without semantic changes.

## Test/Build Signals
- 1 compiletest directive(s), including `pp-exact`.
- Contains a `main` entry point for compiletest execution or reachability of helper functions.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
