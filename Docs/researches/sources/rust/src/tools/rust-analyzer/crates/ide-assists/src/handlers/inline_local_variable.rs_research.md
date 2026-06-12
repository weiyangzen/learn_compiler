# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/inline_local_variable.rs

## Purpose
This handler implements `inline_local_variable`, replacing uses of an immutable local binding with its initializer expression. It works from either the binding site or a selected usage, and can delete the original let binding when all remaining uses are replaced.

## Important APIs/Data Structures
- `inline_local_variable(acc, ctx)` is the assist entry point.
- `InlineData` carries the source `LetStmt` or `LetExpr`, whether the binding should be deleted, the selected target, and references to replace.
- `inline_let` builds `InlineData` from the declaration/binding side.
- `inline_usage` builds `InlineData` from a specific local reference.
- `remove_whitespace` cleans up syntax around a deleted let or binary-expression operand.
- `needs_parens_in_place_of` determines whether the initializer must be parenthesized at a usage site.

## Control Flow
The assist first tries to interpret the cursor as a path expression usage; otherwise it tries a let statement or let expression. Both paths require an immutable single identifier binding. The binding-side path requires the selection to be inside the binding pattern and requires at least one usage. The usage-side path resolves the selected path to a local, rejects mutable locals and multi-source locals such as or-pattern bindings, and deletes the let only when the selected usage is the only reference.

Once `InlineData` is available, the handler gets the initializer expression and computes replacement sites. It rejects references whose search range does not exactly match the name-ref syntax, which avoids macro-renaming hazards. During editing it optionally deletes the let and adjacent whitespace/operator tokens, then replaces every selected name reference with either the initializer or a parenthesized initializer. Record field shorthand is expanded into an explicit field initializer when needed.

## Dependencies
The implementation depends on semantic local resolution and usage search, syntax AST nodes for let statements and let expressions, AST token utilities, and `SyntaxEditor`. It uses `either` to handle `LetStmt` and `LetExpr` with shared logic.

## Integration Points
The assist registers as `AssistId::refactor_inline("inline_local_variable")` and routes edits to the current VFS file. It integrates with rust-analyzer's local definition search so replacement is limited to references in the current file.

## Risks
The macro-safety check is acknowledged as a heuristic. Mutable locals, multi-definition locals, non-identifier patterns, and unused bindings are intentionally unsupported. Inlining arbitrary initializer expressions can duplicate side effects when replacing multiple uses; this assist follows syntax-oriented refactoring behavior and does not perform purity analysis. Whitespace removal around deleted lets has special handling for binary expressions but could be sensitive to unusual formatting.

## Test/Build Signals
Tests cover literal, binary, and call initializers; required parentheses; usage-side inlining; declaration deletion; mutable-local rejection; unused-variable rejection; selection-width checks; let expressions; record shorthand expansion; and formatting cleanup.
