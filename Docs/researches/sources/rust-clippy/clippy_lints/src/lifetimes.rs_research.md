# Research: sources/rust-clippy/clippy_lints/src/lifetimes.rs

## Purpose
This file implements the `Lifetimes` late lint pass for three lifetime simplification lints: `ELIDABLE_LIFETIME_NAMES`, `EXTRA_UNUSED_LIFETIMES`, and `NEEDLESS_LIFETIMES`. It detects explicit lifetime parameters that can be removed, replaced with `'_`, or reported as unused in functions and impl blocks.

## Important APIs/data structures
The public entry point is `Lifetimes::new(conf)`, which stores the configured `Msrv`. The pass implements `LateLintPass` through `check_item`, `check_impl_item`, and `check_trait_item`. Core helpers include `check_fn_inner`, `could_use_elision`, `has_where_lifetimes`, `report_extra_lifetimes`, `report_extra_impl_lifetimes`, and `report_elidable_lifetimes`. `RefVisitor` collects lifetimes from HIR types and tracks nested elision sites and trait object lifetime cases. `LifetimeChecker` records `Usage` entries keyed by `LocalDefId`, including whether a usage occurs in where predicates, bounded types, generic arguments, or non-elidable function positions. `BodyLifetimeChecker` scans bodies for explicit non-static lifetimes that make suggestions unsafe.

## Control flow
The pass dispatches function-like HIR nodes to `check_fn_inner`, skipping external macros and where clauses with problematic lifetimes. Function analysis first rejects type bounds that mention lifetimes in positions where elision would be ambiguous. It then calls `could_use_elision`, which collects input and output reference lifetimes, verifies self-type and body constraints, filters lifetimes from outer scopes and nested elision sites, and computes lifetimes used once in a safely elidable way. If a lint is about to be emitted, proc macro origin is checked before diagnostics are produced. Impl items additionally run `report_extra_impl_lifetimes`, which scans trait refs, self types, and impl item refs.

## Dependencies
The file depends heavily on `rustc_hir` visitors, `LateContext`, `TyCtxt`, `Span`, and `LocalDefId`. It uses `clippy_utils` diagnostics, proc-macro detection, trait method lookup, and `msrvs::EXPLICIT_SELF_TYPE_ELISION`. `itertools` supports formatted diagnostic text and chaining.

## Integration points
`Lifetimes` is registered with `impl_lint_pass!` and is configured from `clippy_config::Conf`. It integrates with rustc HIR traversal through late lint callbacks and relies on `LangItem` checks for function traits when deciding nested elision behavior. Suggestions are emitted as multipart replacements over generic parameter spans and lifetime usage spans.

## Risks
The lint intentionally skips where clauses with lifetimes to avoid false positives. Span context checks and async function suppression protect suggestions from malformed edits. The main risk is over-eliding in complex HRTB, trait object, explicit self type, or macro-generated code, all of which are guarded by explicit checks.

## Test/build signals
Expected tests should cover free functions, trait methods, impl methods, impl generic lifetimes, where predicates, async functions, explicit self types across MSRV boundaries, HRTB/function pointer nesting, proc macro spans, and exact multipart suggestions for removing or replacing lifetime syntax.
