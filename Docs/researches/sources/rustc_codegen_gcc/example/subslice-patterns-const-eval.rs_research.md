# Research: sources/rustc_codegen_gcc/example/subslice-patterns-const-eval.rs

## Purpose
This run-pass example verifies that subslice patterns in arrays evaluate consistently in const evaluation and runtime execution.

## Important APIs/Data Structures
`N(u8)` and `Z` are comparable test element types. Macros `n!`, `z!`, `zed!`, `compare_evaluation!`, and `repeat!` generate repeated pattern tests over value and zero-sized element types.

## Control Flow
`main` expands repeated tests that bind middle, empty, first, and last subslices through by-value, by-reference, and borrowed-array patterns. `compare_evaluation!` evaluates each expression as a constant, through a const fn/static, and at runtime, then asserts equality.

## Dependencies
It depends only on std-derived traits and compile-time const evaluation for array/slice pattern matching.

## Integration Points
`std_tests` compiles and runs this binary, forwarding `TEST_FLAGS` when present. It probes the backend and compiler integration around constants emitted from pattern matching.

## Risks
Failures may stem from const-eval changes or backend handling of promoted/static array values. Zero-sized type cases are important because they can mask pointer/length mistakes in normal arrays.

## Test/Build Signals
All generated `assert_eq!` checks must pass. A compile-time or runtime failure points at subslice pattern const-eval or generated data layout issues.
