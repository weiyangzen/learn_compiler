# Research: sources/rust/src/tools/clippy/clippy_lints/src/functions/mod.rs

## Purpose
This module is the registration and dispatch hub for Clippy lints that inspect function signatures, function bodies, return types, and function-like trait/impl items. It declares the lint metadata for the `functions` family, wires submodules into one `Functions` late lint pass, and provides the early pass for duplicate underscore arguments.

## Important APIs/Data Structures
`EarlyFunctions` is an `EarlyLintPass` that only forwards `check_fn` to `duplicate_underscore_argument::check`. `Functions` stores configuration from `Conf`: `too_many_arguments_threshold`, `too_many_lines_threshold`, `large_error_threshold`, `large_error_ignored`, `avoid_breaking_exported_api`, `trait_ids`, and `msrv`. `Functions::new` resolves configured type and trait paths through `lookup_path_str` into `DefIdSet`s.

The declared lints include `DOUBLE_MUST_USE`, `DUPLICATE_UNDERSCORE_ARGUMENT`, `IMPL_TRAIT_IN_PARAMS`, `MISNAMED_GETTERS`, `MUST_USE_CANDIDATE`, `MUST_USE_UNIT`, `NOT_UNSAFE_PTR_ARG_DEREF`, `REF_OPTION`, `RENAMED_FUNCTION_PARAMS`, `RESULT_LARGE_ERR`, `RESULT_UNIT_ERR`, `TOO_MANY_ARGUMENTS`, and `TOO_MANY_LINES`.

## Control Flow
`LateLintPass::check_fn` computes the function `HirId` and calls the function-body/signature submodules in sequence: argument count, line count, raw pointer deref safety, getter naming, `impl Trait` parameters, and `&Option<T>` signatures. `check_item`, `check_impl_item`, and `check_trait_item` run return-type lints for must-use and result handling, plus trait-specific checks. `check_expr` delegates to `result::check_expr` for closure return types.

## Dependencies
The module depends heavily on rustc HIR lint pass traits, `clippy_config::Conf`, `clippy_utils::msrvs::Msrv`, path lookup utilities, and `DefIdSet` for configured allow/ignore sets. All detailed lint logic lives in sibling modules under `functions/`.

## Integration Points
This pass is integrated into Clippy's lint registration via `impl_lint_pass!`. The configuration values are provided by Clippy's global `Conf`, and the pass delegates into submodules that use rustc type checking, HIR traversal, diagnostics, and source snippets.

## Risks
Ordering matters because several submodules emit diagnostics on the same function span, and broad filters such as exported API avoidance or trait implementation checks are implemented in submodules rather than centrally. Configuration path lookup failures silently omit ignore/allow entries, so incorrect config paths can change lint coverage.

## Test/Build Signals
Build failures would likely surface from rustc API drift in `LateLintPass` signatures, `FnKind` handling, or `DefId` conversions. Lint test coverage should exercise public/private functions, trait items, impl items, closures, configured ignored large errors, allowed renamed-parameter traits, and MSRV-gated result behavior.
