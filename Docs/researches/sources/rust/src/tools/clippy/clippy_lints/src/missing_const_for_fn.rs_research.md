# Research: sources/rust/src/tools/clippy/clippy_lints/src/missing_const_for_fn.rs

## Purpose
Implements `MISSING_CONST_FOR_FN`, suggesting `const fn` for functions and inherent methods whose MIR satisfies minimum const-function rules for the configured MSRV.

## Important APIs/Data Structures
`MissingConstForFn` stores `Msrv`. Helpers include `already_const`, `could_be_const_with_abi`, and `fn_inputs_has_impl_trait_ty`. The central const eligibility check delegates to `is_min_const_fn` over optimized MIR.

## Control Flow
`check_fn` skips tests, entrypoints, external macros, unsatisfiable predicates, closures, already-const functions, trait methods/trait impl methods, const-generic functions, unsupported ABIs, `impl Trait` inputs, trait item methods, too-low MSRV, and proc-macro origins. If optimized MIR qualifies, it suggests inserting `const` before or after visibility.

## Dependencies
Uses Clippy MSRV utilities, MIR const qualification, trait/method helpers, rustc HIR function metadata, ABI data, local def IDs, and type signatures.

## Integration Points
Registered via `impl_lint_pass!`; constructed from `Conf` and run as a late function lint.

## Risks
Const feature stability depends on MSRV and compiler semantics. The one-pass design misses functions that become const after other functions are changed. Public API compatibility makes suggestions behaviorally significant.

## Test/Build Signals
Tests should cover item functions, inherent methods, visibility placement, trait methods, trait impls, closures, ABIs, const generics, `impl Trait`, tests, main, proc macros, MSRV gates, and functions with non-const operations.
