# Research: sources/rust/compiler/rustc_const_eval/src/check_consts/ops.rs

## Purpose
This file defines the concrete non-const operation types, their feature-gate/stability status, diagnostic importance, and diagnostic construction for const-checking errors.

## Important APIs/data structures
`Status` is either `Unstable` with gate metadata or `Forbidden`. `DiagImportance` distinguishes primary from secondary errors. `NonConstOp<'tcx>` requires `status_in_item`, `importance`, and `build_error`. Implementations cover indirect calls, C variadic calls, conditionally const calls, non-const calls, unstable calls, non-const/unstable intrinsics, coroutine operations, inline asm, live drops, escaping `Cell`/mutable borrows, non-string panic, raw pointer comparison, raw pointer-to-int cast, and thread-local access. `build_error_for_const_call` centralizes call diagnostics.

## Control flow
`Checker` instantiates operation structs and asks each for status and diagnostics. Operations that are feature-gated report a gate and whether the gate was prechecked. Function-call operations carry callee/generic/call-source context for precise diagnostics. `build_error_for_const_call` uses trait-selection call-kind analysis to produce better messages for desugarings such as for-loops, `?`, try blocks, operators, and normal calls.

## Dependencies
Dependencies include HIR const contexts/lang items, diagnostics and error codes, inference/trait selection, MIR `CallSource`, type printing, generic args, spans/symbols, feature diagnostics, and crate-specific error structs.

## Integration points
`check.rs` depends on this file for all illegal-operation classification and error creation. `mod.rs` stability helpers influence `Status::Unstable` handling through `ConstCx`. Trait selection integration improves diagnostics for trait and operator calls.

## Risks
Diagnostics must stay synchronized with language feature gates and const-stability policy. Secondary diagnostics should not obscure primary causes. Desugaring-specific messages depend on accurate `CallKind` classification. Suggestions for trait bounds or `LazyLock` must be context-appropriate.

## Test/build signals
Signals include UI stderr tests for every non-const operation, feature-gate tests, const trait diagnostic tests, desugared call diagnostics, staged API unstable-call tests, and diagnostics suggestion applicability checks.
