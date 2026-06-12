# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/flip_or_pattern.rs

## Purpose

This handler implements the `flip_or_pattern` rewrite assist. It swaps the two pattern nodes adjacent to a `|` token in an or-pattern.

## Important APIs and Data Structures

- `flip_or_pattern(acc, ctx)` is the assist entry point.
- `ast::OrPat` confirms the pipe token belongs to an or-pattern.
- `non_trivia_sibling` locates the pattern nodes before and after the pipe while ignoring whitespace and comments.

## Control Flow

The assist requires the cursor to be on a `|` token. It casts the token parent to `ast::OrPat`, finds previous and next non-trivia sibling nodes, and registers a rewrite over the pipe token. The edit swaps the two adjacent pattern nodes in the or-pattern.

## Dependencies

This handler depends only on syntax AST navigation and `SyntaxEditor`; it has no HIR dependency.

## Integration Points

The assist is registered as `AssistId::refactor_rewrite("flip_or_pattern")`. It targets the pipe token and writes a current-file edit through the assist builder.

## Risks

The assist is intentionally local and does not reason about pattern binding side effects. Reordering or-pattern branches is usually equivalent, but binding modes, guards, and incomplete syntax can expose parser edge cases. Leading pipes are rejected naturally because there is no previous pattern node.

## Test and Build Signals

Tests cover target availability, leading-pipe inapplicability, flipping inside a longer or-pattern chain, and flipping before a match guard. Validation uses the standard assist fixture checks.
