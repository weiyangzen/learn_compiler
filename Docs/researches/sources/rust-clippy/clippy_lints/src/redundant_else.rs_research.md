# Research: sources/rust-clippy/clippy_lints/src/redundant_else.rs

## Purpose
This file implements `REDUNDANT_ELSE`, an early lint that finds `else` blocks that can be removed because all preceding `then` branches break control flow.

## Important APIs/Data Structures
`BreakVisitor` determines whether a block or expression always breaks via `return`, `break`, `continue`, match arms, or nested if/else chains. `extract_else_block` and `make_sugg` create a reindented replacement for the else contents.

## Control Flow
`check_stmt` only considers whole-statement `if` expressions outside external macros. It walks through `else if` chains, requiring each then-block to always break. Once it reaches the final else, it emits a suggestion replacing `else { ... }` with the block contents moved outward. Applicability is weakened if local bindings or macro calls appear in the else block.

## Dependencies
The lint uses AST-level expression and statement APIs, early lint context, source snippets, indentation/reindent utilities, and diagnostic suggestions.

## Integration Points
Because it is an `EarlyLintPass`, it runs before type checking and uses syntactic control-flow approximation. It is independent of late HIR lints.

## Risks
Control-flow recognition is intentionally simple and ignores loops. Moving else contents can affect formatting or local binding scope, so applicability is downgraded for cases likely to be unsafe for automatic fixing.

## Test/Build Signals
Tests should include simple returns, break/continue, nested `else if`, match arms, non-breaking branches, loops, local bindings in else blocks, macros, and indentation preservation. Build risks are AST visitor API changes.
