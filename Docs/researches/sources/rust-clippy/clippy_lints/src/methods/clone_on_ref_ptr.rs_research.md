# Research: sources/rust-clippy/clippy_lints/src/methods/clone_on_ref_ptr.rs

## Purpose
Warns on `.clone()` called on reference-counted pointer types and suggests explicit associated `clone` calls such as `Rc::clone(&value)` or `Arc::clone(&value)`.

## Important APIs/Data Structures
The entry point is `check`. It uses `peel_and_count_ty_refs`, rustc ADT diagnostic names for `Rc`, `Arc`, `Weak`, and `Sugg` for receiver formatting. It also checks whether the generic argument is suggestable.

## Control Flow
The check peels receiver references, recognizes the reference-counted pointer family, builds an argument suggestion by adding `&` when needed, strips unnecessary parentheses, and emits an associated-function clone call. If the generic type cannot be printed safely, it uses a placeholder suggestion.

## Dependencies
Uses `clippy_utils` diagnostics and suggestion utilities, rustc type APIs, diagnostic symbols, and `IsSuggestable`.

## Integration Points
Called by the methods dispatcher for `.clone()` calls under `CLONE_ON_REF_PTR`.

## Risks
Suggestion quality depends on printable generic arguments and correct reference peeling. Placeholder applicability is used when the generic type cannot be represented directly.

## Test/Build Signals
Tests should cover `Rc`, `Arc`, `Weak`, references to those types, generic arguments, unsuggestable types, parentheses, and non-ref-counted `clone` calls.
