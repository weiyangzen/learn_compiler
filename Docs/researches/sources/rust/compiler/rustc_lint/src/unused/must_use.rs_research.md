# Research: sources/rust/compiler/rustc_lint/src/unused/must_use.rs

## Purpose

This file implements unused-result linting for `#[must_use]` types/functions, closures, coroutines, operations, and the broader allow-by-default `unused_results` lint. It determines whether a semicolon statement discards a value that should be observed.

## Important APIs and Data Structures

- `UNUSED_MUST_USE`: warn-by-default lint for ignored `#[must_use]` results.
- `UNUSED_RESULTS`: allow-by-default lint for any ignored nontrivial result.
- `UnusedResults`: late lint pass for both lints.
- `IsTyMustUse`: classifies a type as `Yes(MustUsePath)`, `No`, or `Trivial`.
- `MustUsePath`: records why a nested type is must-use, including definitions, boxed/pinned/opaque/trait-object wrappers, tuple elements, arrays, `Result`, `ControlFlow`, closures, and coroutines.
- `is_ty_must_use`: exported helper used to recursively classify result types.

## Control Flow

`UnusedResults::check_stmt` filters to semicolon statements, peels tail expressions out of blocks, and ignores explicit `return`. It first handles `foo().await;` where the awaited opaque future comes from a `#[must_use]` async function, so the diagnostic can name the async function output.

The pass then classifies the expression type with `is_ty_must_use`. Must-use types emit via `emit_must_use_untranslated`; trivial types suppress both lints; ordinary types remain candidates for function and operation checks. `check_fn_must_use` resolves direct calls and method calls to a `DefId` and emits if the callee itself has a `#[must_use]` attribute. Built-in must-use operations such as comparisons, arithmetic, logical/bitwise operations, borrows, unary operations, and `offset_of` then emit operation-specific diagnostics. If no more specific lint fired and the type is not trivial, `UNUSED_RESULTS` is emitted.

`is_ty_must_use` recursively inspects types. It treats unit and uninhabited types as trivial; unwraps `Box` and `Pin`; treats `Result<T, !>` and `ControlFlow<!, T>` like their useful payloads; checks ADT definitions for `#[must_use]`; inspects opaque/projection self bounds and trait objects; recurses into tuple elements and non-empty arrays; and treats closures/coroutines as must-use, mapping async coroutines to the `Future` trait's must-use annotation.

`emit_must_use_untranslated` walks a `MustUsePath` to build descriptions and emits the final diagnostic with suggestions to prepend `let _ =` or wrap block tail expressions, unless the warning is for an inner nested path.

## Dependencies

The implementation depends on HIR statements/expressions, type checking, lang items (`Pin`, `Future`), diagnostic items (`Result`, `ControlFlow`), trait predicate elaboration for opaque/projection bounds, inhabitation queries, `#[must_use]` attribute lookup via `find_attr!`, and diagnostic payloads in `crate::lints`.

## Integration Points

This module is exposed by `unused.rs` as `pub mod must_use`. It cooperates with type-level and function-level `#[must_use]` attributes from HIR/metadata. It also integrates with async lowering by recognizing await desugar matches and opaque futures from async functions.

## Risks

The recursion through nested type wrappers must avoid both false positives and missed nested must-use types. Async/opaque future handling relies on specific lowered HIR and opaque parent relationships. Suggestions depend on accurate macro-ancestor spans and detection of existing `let _ =` prefixes. Empty arrays intentionally avoid linting, while unknown array lengths fall back to ordinary `No`, which may suppress some generic cases.

## Test/Build Signals

Tests should cover ignored `Result`, custom `#[must_use]` types and functions, must-use messages, boxed/pinned/opaque/trait object wrappers, tuples with mixed trivial and must-use elements, arrays, closures, generators/coroutines, async functions and `.await`, built-in operators, block tail expressions, existing `let _ =`, uninhabited types, and `unused_results`. Build signals include changes in coroutine/future type representation, attribute lookup, trait predicate APIs, HIR await desugaring, and diagnostic payload definitions.
