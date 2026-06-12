# Research: sources/rust/compiler/rustc_builtin_macros/src/deriving/coerce_pointee.rs

## Purpose
Generates internal impls needed for smart pointer unsizing/coercion when deriving `CoercePointee`.

## Important APIs/Data Structures
- `expand_deriving_coerce_pointee` is the derive entry point.
- It emits impls for `core::marker::CoercePointeeValidated`, `core::ops::DispatchFromDyn`, and `core::ops::CoerceUnsized`.
- `TypeSubstitution` rewrites occurrences of the pointee type parameter to `__S` in bounds and where clauses.
- Visitor structs detect illegal `#[pointee]` helper attributes outside generic type parameters.
- Local diagnostic structs encode E0802 derive errors.

## Control Flow
Expansion first reports misplaced `#[pointee]` attributes and verifies the target is a nonempty struct. It collects generic arguments and type parameters, chooses the pointee parameter either by being the only type parameter or the sole one marked `#[pointee]`, and validates `?Sized` on that parameter. It constructs the original self type and an alternate self type with pointee replaced by `__S`, rewrites generic bounds/where clauses involving the pointee, inserts `__S`, strips the helper attribute, and pushes three generated impl blocks.

## Dependencies
Uses rustc AST generics, bounds, where predicates, mut/visit APIs, `FlatMapInPlace`, diagnostic derive macros, `ExtCtxt`, `thin_vec`, and local diagnostics.

## Integration Points
Called by builtin derive dispatch. Later coherence/builtin analysis validates `CoercePointeeValidated`; generated `DispatchFromDyn` and `CoerceUnsized` impls enable language-level pointer coercions.

## Risks
Generic rewriting is complex and can miss indirect pointee uses or over-rewrite scoped/bound parameters. `?Sized` detection must recognize global and local `Sized` paths. Target validation error text mentions `repr(transparent)`, but this file mainly checks struct shape while later phases validate representation. Misplaced helper attributes inside nested type/default expressions are deliberately rejected conservatively.

## Test/Build Signals
Tests should cover single and multiple type parameters, required `#[pointee]`, duplicate pointee attrs, `?Sized` in parameter and where clauses, rewritten bounds, const/lifetime generics, invalid targets, missing fields, and generated impl coherence behavior.
