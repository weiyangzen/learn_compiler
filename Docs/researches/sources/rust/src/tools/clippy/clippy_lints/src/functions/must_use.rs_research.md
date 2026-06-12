# Research: sources/rust/src/tools/clippy/clippy_lints/src/functions/must_use.rs

## Purpose
This file implements `DOUBLE_MUST_USE`, `MUST_USE_CANDIDATE`, and `MUST_USE_UNIT` checks for free functions, inherent methods, and trait methods. It detects redundant or useless `#[must_use]` attributes and suggests adding `#[must_use]` to public functions whose return values appear meaningful and side-effect-free.

## Important APIs/Data Structures
The main entry points are `check_item`, `check_impl_item`, and `check_trait_item`. `check_needless_must_use` handles existing attributes; `check_must_use_candidate` decides whether to suggest a new attribute. Helpers include `returns_unit`, `has_mutable_arg`, `is_mutable_pat`, `is_mutable_ty`, `mutates_static`, and `is_mutated_static`.

The code uses `find_attr!` for `MustUse` and `NoMangle`, `is_proc_macro`, `is_entrypoint_fn`, `return_ty`, `trait_ref_of_method`, `is_must_use_ty`, and `for_each_expr_without_closures`.

## Control Flow
For each function-like item, the checker gathers attributes, visibility, body, and function header span. Existing `#[must_use]` attributes are checked for unit/never returns or redundant must-use return types, with special async handling that inspects the future output type. Missing attributes are considered only for exported, non-proc-macro, non-trait-impl functions that do not return unit or a must-use type, have no mutable-looking arguments, do not mutate statics, are not macro-expanded, and are not entrypoints.

## Dependencies
The implementation depends on rustc type inference to inspect async `Future::Output`, HIR attribute access, effective visibility, type freeze checks, and Clippy visitors/source utilities for side-effect heuristics and suggestions.

## Integration Points
`functions/mod.rs` calls this file from item, impl-item, and trait-item hooks. Diagnostics produce removable attributes, insertion suggestions, and notes for future Rust behavior around `ControlFlow`/`Result` must-use treatment.

## Risks
`MUST_USE_CANDIDATE` is intentionally heuristic and may miss non-obvious side effects or over-report functions that perform side effects not seen by the mutable-argument/static checks. Attribute removal is conservative when multiple attributes exist. Async output inference can fail or change with rustc internals.

## Test/Build Signals
Relevant tests should include unit-returning functions with one or multiple attributes, async functions returning must-use and non-must-use outputs, public/private methods, trait default methods, functions mutating statics, mutable argument shapes, entrypoints, proc macros, and no-mangle exclusions.
