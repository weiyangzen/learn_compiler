# Research: sources/rust/tests/pretty/autodiff/autodiff_forward.rs

## Purpose
This pretty-printer test exercises `autodiff forward` syntax and checks that rustc prints the expanded source in a stable form.
The file has 72 source line(s), with about 48 non-comment/nonblank line(s), so it is a focused compiler-regression specimen rather than production library code.

## Important APIs/Data Structures
- functions `f1`, `f2`, `f3`, `f4`, `f5`, `f6`, `f7`, `f8`, `f9`, `inner`, `f10`, `main`; macros/calls of interest `unimplemented`.
- structs `DoesNotImplDefault`.
- Language gates are part of the API surface under test: `autodiff`.

## Control Flow
The source creates for loop so that MIR construction and later passes expose the targeted behavior.

## Dependencies
- import statements: `use std::autodiff::{autodiff_forward, autodiff_reverse}`.
- feature gates: `autodiff`.
- platform/test constraints: `only-nightly`.

## Integration Points
- Integrated with rustc pretty-print tests; `pretty-mode`/`pp-exact` directives compare normalized printed output.

## Risks
- generic substitution and monomorphization can change MIR shape.
- pretty-printer normalization can alter whitespace or token ordering without semantic changes.

## Test/Build Signals
- 4 compiletest directive(s), including `only-nightly`, `pretty-mode:expanded`, `pretty-compare-only`, `pp-exact:autodiff_forward.pp`.
- Contains a `main` entry point for compiletest execution or reachability of helper functions.
- A useful validation path is to run the relevant rustc compiletest suite for this file and inspect emitted MIR/pretty output diffs against the checked patterns.
