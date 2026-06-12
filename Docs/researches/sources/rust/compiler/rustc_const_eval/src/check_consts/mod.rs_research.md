# Research: sources/rust/compiler/rustc_const_eval/src/check_consts/mod.rs

## Purpose
This file is the module root for const-checking. It defines the shared const-checking context and helper functions for const stability and feature allowances.

## Important APIs/data structures
`ConstCx<'mir, 'tcx>` stores the MIR body, `TyCtxt`, typing environment, and optional HIR const context. Methods include `new`, `dcx`, `def_id`, `const_kind`, `enforce_recursive_const_stability`, `is_async`, and `fn_sig`. Public helpers include `rustc_allow_const_fn_unstable` and `is_fn_or_trait_safe_to_expose_on_stable`. The module exports `Qualif` and declares `check`, `ops`, `post_drop_elaboration`, `qualifs`, and `resolver`.

## Control flow
`ConstCx::new` derives typing environment and const context from the MIR body source. Stability enforcement is enabled for const fns in staged API or forced-unstable modes when the function or trait is safe to expose on stable. `fn_sig` handles closure-like definitions specially, otherwise returning the normal function signature. Stable exposure checks recurse from const trait default bodies to the trait and inspect const stability attributes.

## Dependencies
Dependencies include diagnostics, HIR `DefId`/`LocalDefId` and attributes, type signatures/stability, MIR bodies, spans/symbols, and compiler bug helpers.

## Integration points
`check.rs` and `post_drop_elaboration.rs` consume `ConstCx`. Stability helpers are used when deciding whether unstable const operations are allowed and whether recursive const-stability tainting applies.

## Risks
Incorrect `const_kind` detection can either skip required checking or panic when a non-const body is treated as const. Staged API logic affects stable exposure guarantees. Closure signature handling must match type representation.

## Test/build signals
Signals include const-stability UI tests, staged API tests, closure const-checking tests, `rustc_allow_const_fn_unstable` behavior tests, and compiler query/type signature regression tests.
