# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/unwrap_branch.rs

## Purpose
This handler implements `unwrap_branch`, which removes control-flow wrappers and keeps the selected branch body, and `unwrap_block`, which removes braces around a single-expression block in match arms or closures. It supports `if`/`else`, loops, `while`, `for`, match arms, `let else`, and blocks nested in assignments.

## Important APIs/Data Structures
The entry points are `unwrap_branch(acc, ctx)` and `unwrap_block(acc, ctx)`. Helpers include `delete_else_before`, `wrap_let`, `unwrap_branch_place`, `extract_statements`, and `wrap_block_raw`. It uses `either::Either`, `ast::BlockExpr`, `ast::StmtList`, `ast::IfExpr`, `ast::MatchArm`, `ast::LetStmt`, `SyntaxEditor`, `SyntaxFactory`, `SyntaxElement`, `Position`, and `IndentLevel`.

## Control Flow
`unwrap_branch` locates the branch body either from a selected `{` block or a selected `=>` match arm. It wraps non-block expressions into a temporary tail-only block, then climbs ancestors until it reaches the enclosing statement list. During the climb it recognizes control-flow containers, match arms, `let else`, expression statements, and let initializers. For let statements, `wrap_let` rebuilds the assignment around the replacement tail expression. It computes source and destination indentation, extracts the inner statements without braces, optionally appends a semicolon when unwrapping into an expression statement, replaces the chosen container, and removes a preceding `else` token when needed.

`unwrap_block` is narrower: it starts from a `{` token, requires a block expression with only a tail expression and no statements, and requires the parent to be a match arm or closure. It replaces the block with its inner expression and adds a comma for match arms when necessary.

## Dependencies
The handler depends on syntax-only tree navigation and editing, indentation helpers, and AST node edit utilities. It uses `match_ast!` for ancestor classification and `Either` to accept two container kinds in `unwrap_block`.

## Integration Points
Both assists register with refactor rewrite IDs. `unwrap_branch` labels the assist as either "Unwrap branch" or "Unwrap block" depending on whether the selected body is standalone. The file is a central integration point for many syntax forms because it rewrites across statement, expression, and match-arm boundaries.

## Risks
This is formatting- and context-sensitive code. Ancestor climbing must stop at the right container, preserve assignment syntax, avoid invalid unwrapping from non-standalone branches, and delete `else` without damaging surrounding whitespace. Semicolon and comma insertion are high-risk when moving tail expressions into statement contexts or match arms. Let-initializer wrapping is especially delicate because it splits syntax around the original initializer.

## Test/Build Signals
The test suite is broad: tail and statement blocks, simple and nested `if`/`else if`/`else`, loops, while, for, match arms, let-else, single-line blocks, nested blocks, multiple statements, let initializers, block modifiers, labels, branches inside branches, non-standalone rejection, closure blocks, comma insertion, and cursor-position failures.
