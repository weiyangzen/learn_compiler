# Research: sources/rust/tests/ui/parser/suggest_misplaced_generics/existing_generics.rs

## Purpose
This test covers misplaced function generics when another generic parameter list already exists after the function name. It documents issue 103366 behavior for a more complex function signature.

## Important APIs/Data Structures
The file contains invalid `fn<'a, B: 'a + std::ops::Add<Output = u32>> f<T>(_x: B) { }`. The important syntax includes misplaced generics before `f` and existing generics after `f`.

## Control Flow
The parser reads `fn`, expects the function name, and finds `<`. It emits `expected identifier, found '<'` and reports help to place the generic parameter name after the fn name, while also accounting for `f<T>`.

## Dependencies
The file references `std::ops::Add` only in syntax; no external crate setup is required. It depends on function item parsing and generic parameter recovery.

## Integration Points
The UI annotations check both the primary parser error and help text. It integrates with diagnostic logic that must handle already-present post-name generics without generating a broken fix.

## Risks
Combining misplaced and existing generics can produce duplicate or conflicting suggestions. Parser recovery must not lose the bounds inside the misplaced generic list.

## Test/Build Signals
The expected build fails at the `<` after `fn` with the annotated help. Unlike simple rustfix cases, the comment notes that an existing generic list affects whether a suggestion should be shown or how it should be applied.
