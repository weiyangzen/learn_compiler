# Research: sources/rust-clippy/clippy_lints/src/disallowed_methods.rs

## Purpose
Implements configurable `DISALLOWED_METHODS`, warning on configured free functions, constructors, and associated method calls.

## Important APIs/Data Structures
`DisallowedMethods` holds a `DefIdMap<(&'static str, &'static DisallowedPath)>`. `new` calls `create_disallowed_map` with `PathNS::Value` and accepts `DefKind::Fn`, function constructors, and `DefKind::AssocFn`.

## Control Flow
`check_expr` ignores desugared spans, then resolves either `ExprKind::Path` for function-like uses or `ExprKind::MethodCall` using `type_dependent_def_id`. If the resolved `DefId` is configured, it emits `DISALLOWED_METHODS` at the path or method-name span with any configured diagnostic amendment.

## Dependencies
Depends on Clippy config, `DisallowedPath`, HIR expression resolution, and rustc type-dependent method resolution.

## Integration Points
The pass is config-driven and does nothing without `disallowed-methods`. It shares the same `DisallowedPath` reason/replacement mechanism as disallowed types, fields, and macros.

## Risks
Skipping desugarings avoids noise but can hide calls introduced by compiler lowering. Incorrect namespace or `DefKind` filtering would make valid config entries fail during map construction.

## Test/Build Signals
Tests should cover direct function calls, inherent methods, trait methods, constructors, replacement suggestions, reasons, invalid allowed config entries, and desugared code suppression.
