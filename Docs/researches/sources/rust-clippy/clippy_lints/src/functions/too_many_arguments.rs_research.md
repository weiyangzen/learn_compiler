# Research: sources/rust-clippy/clippy_lints/src/functions/too_many_arguments.rs

## Purpose

`too_many_arguments.rs` reports Rust ABI functions and trait methods whose parameter count exceeds the configured threshold.

## Important APIs/Data Structures

The public helpers are `check_fn` and `check_trait_item`, both delegating to `check_arg_number`. It consumes HIR `FnDecl`, `FnKind`, `TraitItem`, `ExternAbi`, and the configured `too_many_arguments_threshold`.

## Control Flow

`check_fn` skips trait impl items and non-Rust ABI function declarations, then counts `decl.inputs`. `check_trait_item` performs the same ABI gate for trait functions. If the count is above threshold, `check_arg_number` emits `TOO_MANY_ARGUMENTS` at the function/header span.

## Dependencies

Dependencies include late lint context, HIR function declarations, local def spans, `is_trait_impl_item`, rustc ABI tags, and Clippy diagnostics.

## Integration Points

The module is called from `Functions::check_fn` and `Functions::check_trait_item`, with thresholds injected by `Functions::new` from Clippy configuration.

## Risks

Risk is low but policy-sensitive: methods count `self` as an input because it is present in HIR declarations, and generated or extern signatures are intentionally excluded. Trait implementations are excluded because implementors cannot choose the trait signature.

## Test/Build Signals

Tests should cover threshold boundaries, methods, trait definitions, trait impl methods, extern functions, closures if skipped by caller/header handling, and custom threshold config.
