# Research: sources/rust/compiler/rustc_builtin_macros/src/alloc_error_handler.rs

## Purpose

This file implements expansion for the `#[alloc_error_handler]` built-in attribute. It validates that the attribute is attached to a function item, preserves the original function, and synthesizes an internal allocation-error handler symbol that adapts the compiler/runtime ABI `(size: usize, align: usize) -> !` to the user-provided handler taking a `core::alloc::Layout`.

## Important APIs/data structures

- `expand` is the attribute macro expander entry point. It validates the attribute name and accepted target shape, then returns the original item plus a generated anonymous const containing the shim function.
- `generate_handler` creates the internal unsafe function named by `global_fn_name(ALLOC_ERROR_HANDLER)`.
- `check_builtin_macro_attribute` verifies that the attribute metadata matches `alloc_error_handler`.
- The generated AST uses `ExtCtxt` constructors for paths, types, parameters, function signatures, blocks, const items, statements, and attributes.

## Control flow

`expand` first checks the built-in macro attribute, clones the original annotatable, and accepts either an item function or an item statement containing a function. If the target is not a function, it emits `AllocErrorMustBeFn` and returns the original item unchanged. For a valid function, it creates a def-site span, generates a shim statement, wraps that statement in an anonymous const of type `()`, preserves statement-versus-item context, and returns both the original item and the generated const.

`generate_handler` builds an unsafe function with two `usize` parameters, `size` and `align`, and return type `!`. The body calls `core::alloc::Layout::from_size_align_unchecked(size, align)`, passes the resulting layout to the user handler, and marks the generated function with `#[rustc_std_internal_symbol]`.

## Dependencies

The file depends on rustc AST constructors and node types, expansion context APIs, allocator symbol helpers from `rustc_ast::expand::allocator`, spans and symbols, `thin_vec`, local diagnostics in `crate::errors`, and `crate::util::check_builtin_macro_attribute`. It does not depend on type checking; it constructs AST for later compiler phases.

## Integration points

The generated symbol is the compiler-known allocation error handler expected by runtime allocation support. The user-facing function remains in the expanded output, while the generated const item provides a private container for the shim. The generated call to `core::alloc::Layout::from_size_align_unchecked` bridges low-level allocator ABI arguments to the stable handler input shape.

## Risks

The expander performs only syntactic validation that the target is a function; signature correctness is left to later phases. Span hygiene matters because generated items use def-site context while the call to the user handler uses the original signature span. The unsafe layout construction assumes the runtime passes valid size/alignment pairs. Statement item support duplicates item matching logic and could drift if annotatable forms change.

## Test and Build Signals

Coverage should come from UI and expansion tests for `#[alloc_error_handler]`, including valid item and item-statement forms, invalid targets, generated symbol linkage, and signature/type errors in later phases. Build coverage is provided by `rustc_builtin_macros`. There are no local unit tests in this file.
