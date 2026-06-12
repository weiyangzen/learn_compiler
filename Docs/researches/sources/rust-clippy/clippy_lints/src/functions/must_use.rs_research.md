# Research: sources/rust-clippy/clippy_lints/src/functions/must_use.rs

## Purpose

`must_use.rs` implements checks for unnecessary `#[must_use]` attributes and public functions or methods that are candidates for adding `#[must_use]`.

## Important APIs/Data Structures

Public helpers are `check_item`, `check_impl_item`, and `check_trait_item`. Core helpers include `check_needless_must_use`, `check_must_use_candidate`, `returns_unit`, `has_mutable_arg`, `is_mutable_pat`, `is_mutable_ty`, `is_mutated_static`, and `mutates_static`.

## Control Flow

For function items, impl items, and provided trait methods, the module reads attributes and visibility. Existing `#[must_use]` is rejected on unit-returning functions and warned as double-must-use when the returned type is already must-use and no custom message is present. Public functions without the attribute are candidates unless they return unit or must-use types, mutate statics, have mutable arguments, are entrypoints, are proc macros, are trait impl methods, or are macro-expanded.

## Dependencies

Dependencies include rustc HIR attributes and function signatures, effective visibility, type information, trait method detection, proc macro detection, entrypoint detection, `is_must_use_ty`, expression visitors, and inference helpers for async future output.

## Integration Points

This module is dispatched by `functions/mod.rs` for items, impl items, and trait items. It relies on shared function-lint configuration only indirectly through visibility and rustc context.

## Risks

Candidate detection is heuristic and intentionally conservative about mutable arguments and side effects, but still can produce false positives for functions with external effects. Async double-must-use handling depends on extracting the future output type correctly.

## Test/Build Signals

Tests should cover unit returns, explicit unit and never types, custom must-use messages, already must-use result types, async functions, public/private visibility, proc macros, no_mangle, entrypoints, mutable arguments, static mutation, and provided trait methods.
