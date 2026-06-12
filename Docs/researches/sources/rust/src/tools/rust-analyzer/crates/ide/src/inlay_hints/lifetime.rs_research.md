# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/inlay_hints/lifetime.rs

## Purpose

This file implements general lifetime elision inlay hints for functions, function pointer types, and function-like path types. It shows inferred elided input lifetimes, output lifetimes, and synthesized generic lifetime binders.

## Important APIs/Data Structures

- `fn_hints`, `fn_ptr_hints`, and `fn_path_hints` are the public entry points.
- `hints_` is the shared engine for lifetime allocation and hint emission.
- `InlayHintCtx::lifetime_stacks` tracks names already in scope to avoid collisions.
- `walk_ty` traverses nested types and finds reference types, function pointers, and function-like path types.
- `LifetimeElisionHints` controls disabled, always, and skip-trivial behavior.

## Control Flow

Each entry point extracts parameter types, optional generic parameter lists, return type, and any `for` binder context, then calls `hints_` with a callback for missing generic parameter lists. The shared engine finds elided references in `self` and ordinary parameters, allocates synthetic lifetime names, and optionally derives names from parameter names.

It then applies Rust lifetime elision rules to determine an output lifetime when possible. If there are no allocated input lifetimes and no output lifetime, it exits. Return type references without explicit lifetimes receive output hints. In skip-trivial mode, purely trivial cases are suppressed. Finally, input reference hints are emitted and synthesized lifetimes are inserted into an existing generic parameter list or displayed as a missing generic/for binder.

## Dependencies

The file uses `FamousDefs`, `FxHashMap`, `walk_ty`, `itertools::Itertools`, `syntax` AST traits, `SmolStr`, `format_smolstr`, and crate-local `InlayHintCtx`.

## Integration Points

The main inlay traversal calls the appropriate entry point for item functions, function pointer types, and path types with parenthesized function trait arguments. The context stack lets nested functions or binders avoid duplicate lifetime names.

## Risks

Lifetime elision rules are compact but easy to get wrong around `self`, explicit `'_`, `'static`, nested function pointers, and function trait paths. `SkipTrivial` depends on the `is_trivial` flag being updated when nested callable types appear. Parameter-name-derived lifetimes need collision handling to avoid invalid or confusing labels.

## Test/Build Signals

Tests cover missing and existing generic parameter lists, named lifetime generation, skip-trivial mode, collision avoidance, function pointers, explicit `for` binders, function traits, and non-generic definition contexts such as const function pointer types.
