# Research: sources/rust/library/compiler-builtins/libm-test/src/generate/case_list.rs

## Purpose

Defines the explicit regression-case generator for `libm-test`. It records hand-written inputs, and optionally expected outputs, for compiler-builtins float operations, integer operations, conversions, comparisons, and libm routines. The file complements random, edge-case, and spaced generators by preserving known tricky values such as high-error `powi` cases and Bessel outputs near overflow.

## Important APIs/Data Structures

`TestCase<Op>` stores `input: Op::RustArgs` plus `output: Option<Op::RustRet>`. The local `cases!` macro builds typed vectors from tuple literals and optional outputs. Per-routine `*_cases()` functions return `Vec<TestCase<op::<name>::Routine>>`. `CaseListInput` abstracts the per-routine list, and `impl_case_list` implements it for every operation enumerated by `libm_macros::for_each_function!`. Public entry points are `get_test_cases_standalone` for known-output tests and `get_test_cases_basis` for basis-backed input-only tests.

## Control Flow

The control path starts in a generated test harness with a `CheckCtx` whose `GeneratorKind` is `List`. The harness calls either standalone or basis accessor. The accessor asserts the expected basis mode, obtains the operation-specific vector through `Op::get_cases()`, then filters by whether `output` is present. Known-output cases become `(input, expected)` pairs; input-only cases become inputs plus a computed count for comparison against Musl or MPFR.

## Dependencies

The file depends on `libm::{hf32, hf64}` and optionally `hf128` for hexadecimal float literals, `crate::op` routine modules, `MathOp` associated types, and `CheckBasis`/`GeneratorKind` validation. It also depends on the macro-generated operation list from `libm_macros`, but the concrete case data is local to this file.

## Integration Points

This is the shared list source for `tests/standalone.rs`, `tests/compare_built_musl.rs`, `tests/multiprecision.rs`, and the generated per-function operation model in `op.rs`. Adding a new operation through the macro list requires a matching `*_cases()` function here, even if it returns an empty vector, because `CaseListInput` is generated for all functions.

## Risks

The largest risk is drift between macro-generated function names and the manually named `*_cases()` functions. Another risk is that cases with explicit outputs bypass external bases, so incorrect literals become authoritative. For basis cases, a `None` output may silently rely on a basis that has different NaN/sign/overflow behavior unless precision overrides cover it.

## Test/Build Signals

Build failures occur if a generated `impl_case_list` references a missing `*_cases()` function or an input/output literal does not match `Op::RustArgs`/`Op::RustRet`. Runtime signals come from standalone, Musl, and MPFR list tests. The `GeneratorKind::List` assertions catch accidental use by random/edge/spaced harnesses.
