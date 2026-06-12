# Research: sources/rust/src/tools/clippy/clippy_lints/src/types/mod.rs

## Purpose
This module declares and orchestrates Clippy's type-shape lints: borrowed boxes, boxed collections, linked lists, nested options, owned `Cow`, shared buffers, `Rc<Mutex<_>>`, redundant allocation, type complexity, and `Vec<Box<T>>`.

## Important APIs/Data Structures
The main pass is `pub struct Types` with configuration fields `vec_box_size_threshold`, `type_complexity_threshold`, and `avoid_breaking_exported_api`. `CheckTyContext` carries traversal state: trait-impl context, body/local context, exported API status, and nested-call status.

## Control Flow
The `LateLintPass` hooks collect type positions from function signatures, statics/consts, impl consts, fields, trait items, and typed locals. `check_fn_decl` skips trait impls and recurses into parameter and return types. `check_ty` suppresses macro expansions and trait impls, runs `type_complexity` at top-level type visits, then delegates to individual helper modules for path types before recursively walking generic arguments, references, slices, arrays, pointers, and tuples.

## Dependencies
It depends on `clippy_config::Conf`, rustc HIR item/type nodes, effective visibility data, and all sibling helper modules in `types/`.

## Integration Points
This is the registration point for the `Types` lint pass via `impl_lint_pass!`. Configuration from `Conf` controls thresholds and exported API behavior. The helper modules rely on the traversal and context filtering performed here.

## Risks
The recursive traversal stops after the first triggered lint for a path branch, which avoids noisy duplicates but may hide secondary issues. Exported API gating must stay synchronized with documentation for type-changing lints. HIR context mistakes can lint trait implementations or public APIs incorrectly.

## Test/Build Signals
Tests should cover every hook that supplies a type position, nested generics, local body types, closures, trait items, impl items, exported API suppression, and threshold configuration. Build sensitivity is high around rustc HIR node shapes and visibility APIs.
