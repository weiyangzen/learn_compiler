# Research: sources/rust/src/tools/clippy/clippy_lints/src/functions/not_unsafe_ptr_arg_deref.rs

## Purpose
This module implements `NOT_UNSAFE_PTR_ARG_DEREF`, which warns when exported safe functions or provided trait methods accept raw pointer arguments and may dereference them or pass them to unsafe functions.

## Important APIs/Data Structures
Entry points are `check_fn` and `check_trait_item`. `check_raw_ptr` performs the shared analysis. `raw_ptr_arg` maps raw-pointer binding parameters to `HirId`s, and `check_arg` emits the lint when an unsafe use references one of those bindings.

## Control Flow
The checker skips closures, extracts function safety from the `FnKind`, and proceeds only for safe exported functions. It collects raw pointer parameters from input patterns, traverses the body with `for_each_expr`, and flags direct unary dereference, calls to unsafe function values, and calls to unsafe methods when the raw pointer binding is passed as receiver or argument.

## Dependencies
It depends on HIR body traversal, type checking for parameter and callee types, `is_unsafe_fn`, `iter_input_pats`, and Clippy's local-resolution helpers.

## Integration Points
`functions/mod.rs` invokes `check_fn` for normal functions/methods and `check_trait_item` for provided trait methods. The lint relies on `effective_visibilities` to avoid private APIs.

## Risks
The analysis is local and shallow. It does not follow raw pointers through aliases, containers, helper functions, field accesses, or private callees. It can miss dereferences hidden behind abstractions and may over-warn on unsafe calls that do not actually dereference the pointer.

## Test/Build Signals
Tests should cover exported safe functions, private functions, `unsafe fn`, direct dereference, unsafe free and method calls, provided trait methods, closures, pointer aliases, and non-binding patterns. Build sensitivity is mostly around HIR `FnKind`, method-call safety, and `RawPtr` type APIs.
