# Research: sources/rust-clippy/clippy_lints/src/missing_const_for_fn.rs

## Purpose
Implements `MISSING_CONST_FOR_FN`, a nursery lint suggesting `const fn` for functions and methods whose MIR qualifies as minimum const under the configured MSRV.

## Important APIs/Data Structures
`MissingConstForFn` stores `msrv: Msrv`. Helper functions include `already_const`, `could_be_const_with_abi`, and `fn_inputs_has_impl_trait_ty`. The lint uses `is_min_const_fn` over optimized MIR for the final qualification.

## Control Flow
`check_fn` skips tests, external macros, entrypoints, functions with unsatisfiable predicates, closures, already-const functions, const generic params, unsupported ABIs, trait methods/trait impl methods, `impl Trait` inputs, trait item parents, insufficient MSRV, and proc-macro-originated code. It then obtains optimized MIR and, if `is_min_const_fn` succeeds, suggests inserting `const` after visibility or at the item start.

## Dependencies
The lint depends on Clippy MSRV helpers, MIR qualification, rustc ABI metadata, HIR function classification, type signatures, trait method detection, and proc-macro filtering.

## Integration Points
Constructed from `Conf` and registered with `impl_lint_pass!`. It integrates with rustc const-stability boundaries via MSRV checks for `const if/match`, `const extern "C" fn`, and unstable extern const support.

## Risks
The lint is single-pass: once a callee becomes const, dependent functions may only be suggested on a later run. Public API constness is semver-sensitive. MIR qualification and const feature stabilization are moving targets, so incorrect suggestions are possible around stable/nightly differences.

## Test/Build Signals
Tests should cover free functions, inherent methods, trait methods, trait impls, extern ABIs, const generics, `impl Trait` inputs, proc macros, tests, entrypoints, and MSRV gating. Build signals include MIR API, ABI enum, and const-qualification changes.
