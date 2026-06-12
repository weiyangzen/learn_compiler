# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/remove_mut.rs

## Purpose
Implements `remove_mut`, a syntax refactor that removes a `mut` keyword at the cursor.

## Important APIs/data structures
- `remove_mut(acc, ctx)` is the assist entry point.
- `ctx.find_token_syntax_at_offset(T![mut])` finds the target token.
- `SyntaxKind::WHITESPACE` is used to remove the following separating space when present.
- `SyntaxEditor` performs token deletion.

## Control flow
1. Finds the `mut` token at the cursor.
2. Registers a refactor targeting that token's range.
3. In the edit, creates an editor rooted at the token parent.
4. Deletes a following whitespace token if present.
5. Deletes the `mut` token and records the file edit.

## Dependencies
- Depends only on syntax token matching and local token editing.
- No HIR or borrow-checker data is used.

## Integration points
- Registered as `AssistId::refactor("remove_mut")`.
- Useful as a generic primitive assist and likely invoked from diagnostics or manual assist lists when the cursor is on `mut`.

## Risks
- It does not check whether removing `mut` preserves compilation; callers rely on user intent or diagnostics.
- Whitespace handling is minimal and focused on the common `mut name` or `mut self` shape.
- Because it matches any `mut` token, semantic filtering must be handled elsewhere if needed.

## Test/build signals
- The file has no local test module in the listed excerpt; behavior is small enough to be covered by generic assist infrastructure or external tests.
- Build signal is successful compilation against syntax token APIs.
