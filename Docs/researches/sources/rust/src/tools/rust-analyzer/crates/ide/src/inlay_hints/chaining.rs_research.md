# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/inlay_hints/chaining.rs

## Purpose
This file implements type hints for multiline method or field chains. It displays the receiver expression type at line breaks before a following dot, helping users track chain transformations.

## Important APIs/Data Structures
The main API is `pub(super) fn hints(...) -> Option<()>` for an `ast::Expr`. It uses `Semantics::type_of_expr`, shared `label_of_ty`, `TypeHintsPlacement`, and syntax sibling token scanning with `Direction::Next` and `NodeOrToken`.

## Control Flow
The pass exits unless `chaining_hints` is enabled and skips record expressions. It descends through attributes, then scans sibling tokens after the expression while ignoring comments and same-line whitespace. A chaining point is recognized when the next meaningful token sequence is newline whitespace followed by `.`. It resolves the expression type, skips unknown types and empty-field unit structs in simple path expressions, renders a type label, optionally extends the range to the newline for end-of-line placement, and emits an `InlayKind::Chaining` hint after the expression.

## Dependencies
The file depends on HIR type analysis, famous definitions for type label links, syntax token kinds, and shared type-label rendering from the inlay hint module.

## Integration Points
The parent traversal calls this for expressions. It is tightly integrated with type hint rendering and type hint placement configuration. Its tests include utilities for normalizing linked locations when asserting labels.

## Risks
Chain detection is lexical and depends on sibling token layout; comments and whitespace handling must stay consistent with formatter behavior. Some path expressions are hidden to avoid noisy unit struct hints, but that heuristic may miss other obvious receiver cases. Macro-expanded or attribute-descended expressions can affect source ranges.

## Test/Build Signals
Inline tests cover comment-separated chains, no-newline suppression, linked locations, generic chain types, iterator chains, end-of-line placement, and edge cases around record expressions and empty structs.
