# Research: sources/rust-clippy/clippy_lints/src/default_instead_of_iter_empty.rs

## Purpose
This file implements `DEFAULT_INSTEAD_OF_ITER_EMPTY`, which replaces `std::iter::Empty::<T>::default()` with the more idiomatic `std::iter::empty::<T>()`.

## Important APIs and Data Structures
- `DefaultIterEmpty` is a stateless late lint pass.
- `check_expr` recognizes calls on the diagnostic item `IterEmpty`.
- `make_sugg` extracts an optional generic item type and builds the `iter::empty` call.

## Control Flow
The pass matches zero-argument calls where the callee is a type-relative path and the base type resolves to `std::iter::Empty` or `core::iter::Empty`. It requires the expression and type path to share syntax context. It chooses `std` or `core`, then builds a suggestion with explicit turbofish if the original `Empty` path supplied a type argument.

## Dependencies
The file uses Clippy diagnostics, source snippets, path helpers, `std_or_core`, and symbols. Rustc dependencies include HIR expressions, generic args, qualified paths, type paths, def resolution, syntax contexts, and late lint APIs.

## Integration Points
This standalone late lint pass emits `DEFAULT_INSTEAD_OF_ITER_EMPTY`. It integrates with path resolution rather than textual matching, so aliases resolving to `IterEmpty` can be handled when the HIR shape matches.

## Risks
Generic argument extraction only looks for type arguments on the last path segment. Complex aliases or inferred types may produce less precise suggestions. The context equality check protects against macro hygiene issues but may skip valid cases.

## Test and Build Signals
Tests should cover explicit and inferred `Empty` type arguments, `std` and `core`, imported paths, macro contexts, and non-`Empty` types with `default`. Build signals include diagnostic item changes for `IterEmpty` and HIR generic-argument shape changes.
