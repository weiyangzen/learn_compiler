# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/generate_is_empty_from_len.rs

## Purpose

This handler implements `generate_is_empty_from_len`, which adds a conventional `is_empty(&self) -> bool` method to an impl that already has a valid `len(&self) -> usize` method.

## Important APIs and Data Structures

- `generate_is_empty_from_len` is the assist entry point.
- `get_impl_method` resolves methods on the impl self type by using HIR method candidate iteration.
- `hir::Name` and `sym::{len,is_empty}` provide canonical method names.

## Control Flow

The assist finds a function at the cursor and requires its syntax name to be `len`. It rejects `len` functions with regular parameters. It finds the enclosing impl, resolves the actual `len` method candidate, and requires its return type to be `usize`. It then checks whether `is_empty` is already available for the impl self type. If not, it inserts a hard-coded `#[must_use] pub fn is_empty(&self) -> bool { self.len() == 0 }` immediately after the resolved `len` method source range.

## Dependencies

The file uses HIR source mapping, method lookup, return type inspection, and symbol names. It uses syntax only to find the function and enclosing impl. Assist integration is via `AssistId`, `AssistContext`, and `Assists`.

## Integration Points

The assist registers as `generate_is_empty_from_len`. It depends on semantic method lookup instead of only scanning the current impl text, so it can detect `is_empty` candidates beyond the immediate syntax position, including another impl for the same type.

## Risks

The generated method is always `pub`, regardless of the visibility of `len` or the containing type. It assumes `self.len() == 0` is the desired semantics. Because the existing-method check uses method candidates, an `is_empty` in a different impl makes the assist unavailable. The insertion text is hard-coded rather than syntax-factory generated, so formatting is fixed to the expected impl indentation.

## Test and Build Signals

Tests cover non-`len` functions, `len` with parameters, existing `is_empty`, non-`usize` `len`, successful generation, insertion among multiple methods, and non-applicability when `is_empty` exists in another impl.
