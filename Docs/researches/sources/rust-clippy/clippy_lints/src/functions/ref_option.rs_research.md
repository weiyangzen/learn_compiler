# Research: sources/rust-clippy/clippy_lints/src/functions/ref_option.rs

## Purpose

`ref_option.rs` warns when function signatures use `&Option<T>` where `Option<&T>` is more idiomatic and often more efficient.

## Important APIs/Data Structures

The key helpers are `check_ty`, `check_fn_sig`, `check_fn`, and `check_trait_item`. It uses HIR type nodes, typed `FnSig`, `option_arg_ty`, and multipart suggestions over parameter and return type spans.

## Control Flow

`check_fn_sig` zips HIR input types with typed signature inputs and also checks the return type. `check_ty` recognizes immutable references to `Option<T>` whose inner type is not already a reference, reconstructs `Option<&'a T>` from the original HIR spans and lifetime, and records fixes. Function-level entry points skip exported APIs when configured, external macros, trait impl items, proc macros, and handle closures by deriving their closure signature.

## Dependencies

Dependencies include late lint context, lint context source-map checks, proc-macro detection, trait-impl detection, HIR/ty `Mutability`, snippet extraction, and Clippy's option type helper.

## Integration Points

The module is dispatched by `functions/mod.rs` for ordinary functions, closures, and trait items. It respects the global `avoid_breaking_exported_api` configuration.

## Risks

Suggestion risk is why applicability is unspecified: changing signatures requires call-site and body updates that this lint cannot perform. Span reconstruction around lifetimes and qualified option paths also needs careful tests.

## Test/Build Signals

Tests should cover parameters, returns, closures, trait items, exported API config, lifetimes, qualified `std::option::Option`, already-referenced inner types, mutable references, proc macros, and trait impl exclusions.
