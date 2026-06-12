# Research: sources/rust-clippy/clippy_lints/src/functions/renamed_function_params.rs

## Purpose

`renamed_function_params.rs` lints trait implementation methods whose parameter names differ from the names in the trait declaration.

## Important APIs/Data Structures

The module exposes `check_impl_item`. `RenamedFnArgs` stores replacement suggestions and can build a `MultiSpan`. `is_from_ignored_trait` consults the configured ignored trait `DefIdSet`.

## Control Flow

`check_impl_item` verifies the impl item is a non-expanded function inside a trait impl, finds the corresponding trait item, skips configured ignored traits, then compares default parameter identifiers from the trait with current body parameter identifiers. Non-underscore names that differ are collected and suggested back to the default names.

## Dependencies

Dependencies include HIR impl items and parent nodes, trait item lookup, body parameter identifiers, `DefIdSet`, `MultiSpan`, rustc identifiers, and Clippy diagnostics.

## Integration Points

It integrates through `Functions::check_impl_item` and uses configuration resolved in `Functions::new` from `allow_renamed_params_for`.

## Risks

The lint intentionally ignores `_` and names starting with `_`, and it assumes iterator sizes match via a debug assertion. It cannot know whether a rename is semantically useful locally, so suggestions are unspecified applicability.

## Test/Build Signals

Tests should cover simple trait impl renames, multiple parameters, `_` and `_name` exclusions, ignored traits from config, macro-expanded impls, default methods, and matching names.
