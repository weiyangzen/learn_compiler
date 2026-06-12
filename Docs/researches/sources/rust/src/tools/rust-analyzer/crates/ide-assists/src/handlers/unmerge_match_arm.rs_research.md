# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/unmerge_match_arm.rs

## Purpose
This handler splits a match arm with an `|` pattern into two match arms with identical guards and bodies. It lets a user extract the patterns after the selected pipe into a new arm.

## Important APIs/Data Structures
The entry point is `unmerge_match_arm(acc, ctx)`. It uses `ast::OrPat`, `ast::MatchArm`, `ast::Pat`, `IndentLevel`, `SyntaxEditor`, `Position`, `SyntaxKind`, `Direction`, and token `T![|]`.

## Control Flow
The assist finds a pipe token at the cursor and casts its parent to an `OrPat`. It rejects a selected leading pipe. It finds the containing match arm and body, collects all pattern nodes after the selected pipe, and rejects if none exist. During editing, it builds the new pattern as either the single following pattern or a new `OrPat` preserving leading-pipe style. It deletes the selected pipe and all following pattern tokens from the original `OrPat`, then inserts a new match arm after the old one with matching indentation, copied guard, copied body, and comma handling.

## Dependencies
The handler is syntax-only and relies on AST construction to create the new arm. It uses `is_block_like` and existing comma tokens to determine whether to insert punctuation.

## Integration Points
The assist registers as `unmerge_match_arm` and edits the parent match arm list. It integrates with match-arm formatting by inserting a newline and `IndentLevel::from_node(match_arm.syntax())`.

## Risks
Comma handling is subtle because Rust match arms can omit commas after block-like bodies. The deletion range is token-index based and adjusts for preceding whitespace; malformed trivia around pipes could affect results. Leading and trailing pipes are treated conservatively to avoid invalid patterns.

## Test/Build Signals
Tests cover single-pipe arms, guards, leading and trailing pipes, multiple pipes, inserting commas when required, and preserving existing comma behavior.
