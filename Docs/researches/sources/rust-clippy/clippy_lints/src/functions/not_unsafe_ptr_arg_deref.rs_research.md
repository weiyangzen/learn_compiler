# Research: sources/rust-clippy/clippy_lints/src/functions/not_unsafe_ptr_arg_deref.rs

## Purpose

`not_unsafe_ptr_arg_deref.rs` detects exported safe functions that may dereference raw pointer parameters or pass them into unsafe functions.

## Important APIs/Data Structures

Public helpers are `check_fn` and `check_trait_item`, both delegating to `check_raw_ptr`. Supporting helpers are `raw_ptr_arg` for collecting raw-pointer parameter bindings and `check_arg` for detecting use of those bindings.

## Control Flow

`check_raw_ptr` runs only for safe exported functions. It collects input patterns whose typed pattern type is a raw pointer, then walks all expressions. It reports when one of those raw-pointer locals is directly dereferenced, passed to an unsafe free function, used as the receiver of an unsafe method, or passed as an unsafe method argument.

## Dependencies

Dependencies include HIR function signatures and bodies, `iter_input_pats`, effective visibility, type checking, `is_unsafe_fn`, expression traversal, `HirIdSet`, and raw pointer type kinds.

## Integration Points

The module integrates into `Functions::check_fn` and `Functions::check_trait_item`, covering normal functions/methods and provided trait methods while skipping closures.

## Risks

Known limitations are local: it does not track raw pointers through assignments, references, containers, or helper calls, and it does not recursively inspect private functions. It also only reasons about raw pointer parameters, not raw pointers derived from safe parameters.

## Test/Build Signals

Tests should cover direct deref, unsafe function calls, unsafe method calls, safe functions, unsafe functions, private functions, trait provided methods, pointer aliases through locals, non-pointer parameters, and exported visibility.
