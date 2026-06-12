# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/move_const_to_impl.rs

## Purpose
Implements the `move_const_to_impl` refactor for rust-analyzer assists. It moves a local `const` item declared inside a method body into the surrounding inherent `impl` block as an associated constant, then rewrites references inside the original method to `Self::CONST_NAME`.

## Important APIs/data structures
- `move_const_to_impl(acc, ctx)` is the single assist entry point.
- `AssistContext` provides AST lookup, HIR semantics, file ids, offset, config, and database access.
- HIR types used for safety and search include `AsAssocItem`, `AssocItemContainer`, `FileRange`, `HasSource`, `Definition::Const`, and `SearchScope`.
- Syntax APIs include `ast::Const`, `ast::Fn`, `ast::AssocItem`, `AstNodeEdit::reset_indent`, `AstNodeEdit::indent`, `IndentLevel`, and `SyntaxKind::WHITESPACE`.
- `AssistId::refactor_rewrite("move_const_to_impl")` registers the assist as a rewrite refactor.

## Control flow
1. Finds an `ast::Const` at the cursor and rejects the assist if the cursor is inside the const body.
2. Walks ancestors to find the containing function, resolves it to a HIR assoc item, and requires that it belongs to an inherent impl rather than a trait impl or trait definition.
3. Resolves the local const definition, its name, and the impl assoc item list.
4. Checks the impl self type for any existing associated item with the same name to avoid obvious name conflicts.
5. On edit, searches uses of the local const only within the parent function range, deletes the local const and following whitespace, replaces each use with `Self::<name>`, and inserts the const near the start of the impl after existing associated consts.
6. Reindents the moved const to the impl item indentation and adds a blank-line fixup when it becomes the first impl item.

## Dependencies
- Depends on HIR semantic resolution to prove the local const is inside an inherent impl method.
- Depends on rust-analyzer search infrastructure to find references in the method body.
- Depends on syntax editing and AST indentation helpers for preserving formatting.
- Does not depend on broader project state beyond the current file and HIR database.

## Integration points
- Integrated through the ide-assists handler registry as a refactor rewrite assist.
- Uses `SourceChangeBuilder` operations through `Assists::add` to delete, replace, and insert text in the same file.
- Uses `Definition::Const(...).usages` to coordinate semantic reference rewriting with text edits.
- Uses edition-aware name display when writing `Self::C` references.

## Risks
- The file explicitly notes a rare correctness risk when the self type implements a trait with an associated const of the same name; the assist avoids expensive full trait conflict checks.
- Insertion is heuristic: it places the const after leading associated consts and assumes standard Rust formatting.
- HIR or source mapping failure makes the assist unavailable rather than attempting a syntax-only move.
- The assist only rewrites uses in the parent function, so future behavior changes should preserve that tight search scope.

## Test/build signals
- The test module uses `check_assist` and `check_assist_not_applicable`.
- Covered cases include top-level consts, free functions, cursor inside the const body, trait impl rejection, duplicate associated item rejection, insertion ordering, doc/comment preservation, indentation, and reference rewriting.
- Build signal is normal compilation of the ide-assists crate plus the rust-analyzer assist fixture tests.
