# Research: sources/rust/src/tools/clippy/clippy_lints/src/functions/too_many_arguments.rs

## Purpose
This file implements `TOO_MANY_ARGUMENTS`, warning when Rust ABI functions or trait methods exceed a configured parameter-count threshold.

## Important APIs/Data Structures
The public entry points are `check_fn` and `check_trait_item`. `check_arg_number` compares `FnDecl::inputs.len()` against the configured `too_many_arguments_threshold`.

## Control Flow
For normal functions, the checker skips trait implementation methods and non-Rust ABI declarations. Trait items are checked directly when their ABI is Rust. When the count is greater than the threshold, the lint is emitted on the function span.

## Dependencies
It depends on HIR `FnDecl`, `FnKind`, `ExternAbi`, `LocalDefId`, Clippy `is_trait_impl_item`, and diagnostics.

## Integration Points
`functions/mod.rs` invokes this from `check_fn` and `check_trait_item`, passing the threshold from `Conf`.

## Risks
The lint uses raw syntactic argument count and does not account for semantic grouping, builder patterns, or generated APIs beyond existing skip conditions. Extern and trait-impl skips avoid false positives but also omit some user-controlled code.

## Test/Build Signals
Tests should cover threshold boundaries, free functions, inherent methods, trait methods, trait impl methods, extern functions, and Rust ABI functions with receiver arguments.
