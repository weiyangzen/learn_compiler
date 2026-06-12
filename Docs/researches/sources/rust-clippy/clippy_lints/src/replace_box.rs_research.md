# Research: sources/rust-clippy/clippy_lints/src/replace_box.rs

## Purpose
This file implements `REPLACE_BOX`, which detects assigning `Default::default()` or `Box::new(value)` to an existing `Box<T>` and suggests replacing the boxed contents instead of allocating a new box.

## Important APIs/Data Structures
`ReplaceBox` caches consumed locals per loaded body using `consumed_locals` and `loaded_bodies`. `MovedVariablesCtxt` implements `ExprUseVisitor` delegate methods to identify moved locals. Helpers include `is_default_call`, `get_box_new_payload`, and `local_base`.

## Control Flow
`check_expr` finds assignments whose LHS type is `Box<T>`, rejects macro spans, late-initialized locals, and locals or field chains that have been consumed. If the RHS is default-equivalent and `T: Default`, it suggests `*lhs = Default::default()`. If the RHS is `Box::new(arg)` and `T` is sized, it suggests `*lhs = arg`. `check_body_post` clears cached state at body boundaries.

## Dependencies
It uses rustc HIR assignment/type data, expression-use visitor infrastructure, place/projection APIs, Clippy default-call and initialization helpers, trait checks, smallvec/fx hash sets, and suggestion builders.

## Integration Points
The lint is a late expression pass with body-scoped state. It depends on rustc type information for `Box<T>`, `Default`, moves, and local initialization.

## Risks
Replacing allocation with assignment changes drop timing of the old boxed value and can be invalid for moved locals or late initialization. The implementation filters moved and uninitialized places to avoid invalid suggestions.

## Test/Build Signals
Tests should cover direct locals, field chains, moved locals, late initialization, `Default::default`, custom default-equivalent calls, `Box::new`, unsized inner types, macro spans, and body cache reset. Build risks include ExprUseVisitor and boxed type APIs.
