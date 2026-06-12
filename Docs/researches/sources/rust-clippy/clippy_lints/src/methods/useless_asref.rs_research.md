# Research: sources/rust-clippy/clippy_lints/src/methods/useless_asref.rs

## Purpose
Detects `as_ref` or `as_mut` calls that do not change the effective type, and `as_ref().map(Clone::clone)`-style patterns that can be direct clones.

## Important APIs/Data Structures
The entry point is `pub(super) fn check`. Helpers include `get_enum_ty`, `check_qpath`, `is_calling_clone`, and `lint_as_ref_clone`.

## Control Flow
For trait `AsRef`/`AsMut`, the check compares peeled base types and reference depths; redundant calls are replaced by the receiver, with extra dereferences in constructor contexts when needed. For `Option`/`Result` inherent `as_ref/as_mut`, it detects a following `map` that calls `Clone::clone` and suggests cloning the original receiver when safe.

## Dependencies
Uses type visitors, reference peeling, parent-expression inspection, clone trait diagnostics, adjustment checks, snippets, and diagnostics.

## Integration Points
Emits `USELESS_ASREF` for candidate `as_ref`/`as_mut` method calls.

## Risks
Reference-depth changes can still affect closures and constructor calls, so the module has explicit exclusions and deref compensation. Clone suggestions avoid types that should call `Arc::clone`-style functions.

## Test/Build Signals
Tests should include redundant trait calls, useful reference-depth changes, constructor contexts, option/result clone maps, overloaded derefs, and clone-as-function types.
