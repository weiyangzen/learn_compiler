# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/completions/lifetime.rs

## Purpose

This file completes Rust lifetimes and loop/block labels after a leading apostrophe. Lifetime and label completions are intentionally separated from ordinary identifier completion because the fake parse tree used for completion inserts an identifier, while lifetime syntax is only valid when the user has typed `'`.

## Important APIs/Data Structures

The production entry points are `complete_lifetime` and `complete_label`. Both consume a `LifetimeContext`, which contains a `LifetimeKind` from `context.rs`.

`complete_lifetime` uses raw scope iteration to find `ScopeDef::GenericParam(LifetimeParam)`, then adds built-ins such as `'static` and, in selected generic-definition contexts, `'_`. `complete_label` scans raw scope names for `ScopeDef::Label`.

## Control Flow

`complete_lifetime` first requires `LifetimeKind::Lifetime`; other lifetime contexts return immediately. It then adds all in-scope lifetime generic params, always adds `'static`, and adds `'_` only when not completing a lifetime-param bound and when the generic definition is present and not a function or impl.

`complete_label` requires `LifetimeKind::LabelRef`, then adds only label definitions from the raw scope.

Both functions use `process_all_names_raw` rather than the filtered variant because lifetime and label entries are lexical scope constructs, not ordinary exported item completions.

## Dependencies

The file depends on HIR names, scope definitions, and symbols, especially `sym::tick_static` and `sym::tick_underscore`. It depends on `CompletionContext`, `LifetimeContext`, `LifetimeKind`, and the `Completions` adders for lifetimes and labels.

## Integration Points

These completions are driven by `CompletionAnalysis::Lifetime` from `context.rs`. They integrate with the source range logic that treats `CHAR` tokens as one-character lifetime completion ranges when only `'` has been typed.

## Risks

Because lifetime completion depends on parser recovery around an apostrophe, small syntax-analysis changes can suppress completions or make them appear in invalid contexts. The conditions for `'_` are subtle and tied to Rust lifetime elision rules, so expanding them incorrectly could suggest invalid code.

## Test/Build Signals

Tests cover editing a partial lifetime, references with and without explicit type syntax, self references, generic argument lists, where predicates, type bounds, associated type bounds where lifetime completion must not appear, lifetime parameter lists, and label completion in loops, blocks, while conditions, for iterables, and loops with values.
