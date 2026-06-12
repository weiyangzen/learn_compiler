# Research: sources/rust/compiler/rustc_codegen_gcc/example/subslice-patterns-const-eval.rs

## Purpose

`subslice-patterns-const-eval.rs` checks that array subslice patterns produce the same values in const evaluation and runtime execution.

## Important APIs and Data Structures

- `N(u8)` and `Z` are comparable test element types.
- Macros `n!`, `z!`, and `zed!` build arrays of populated and zero-sized elements.
- `compare_evaluation!` compares a const item, const fn static, and runtime value for the same expression.
- `repeat!` expands each pattern test for both `N` and `Z`.

## Control Flow

`main()` expands repeated tests covering middle subslices, empty subslices, trailing element extraction, by-value and by-reference bindings, and destructuring through references. Each case is evaluated as a constant, through a const fn/static, and at runtime, then compared with assertions.

## Dependencies

The file depends on standard derive traits, const evaluation support for pattern matching, subslice patterns, macro expansion, and runtime assertions.

## Integration Points

`std_tests` compiles and runs this example, optionally passing `TEST_FLAGS` from the environment. It targets const-eval lowering consistency and backend runtime layout for arrays, slices, and zero-sized types.

## Risks

Failures can come from const-eval behavior, pattern lowering, array layout, or reference promotion. The macro-heavy structure makes expanded failures less direct to trace.

## Test and Build Signals

Signals include successful compilation and all const-versus-runtime `assert_eq!` checks passing when run by `std_tests`.
