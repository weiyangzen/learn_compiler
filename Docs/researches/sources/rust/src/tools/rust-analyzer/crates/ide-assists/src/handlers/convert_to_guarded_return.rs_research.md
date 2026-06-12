# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/convert_to_guarded_return.rs

## Purpose
Implements `convert_to_guarded_return`, a refactoring that flattens a positive conditional into early exit guards. It supports both `if`/`if let` blocks and plain `let` statements whose initializer is an `Option` or `Result`-like try enum.

## Important APIs/Data Structures
The entry point dispatches to `if_expr_to_guarded_return` or `let_stmt_to_guarded_return`. `ElseBlock` captures an existing else branch and the early-exit kind. `EarlyKind` represents `continue`, labeled `break`, or `return` and knows how to generate the matching early expression. Helpers include `flat_let_chain`, `clean_stmt_block`, `is_early_block`, `is_never_else_branch`, and `container_of`.

## Control Flow
For `if` expressions, the cursor must be in the `if` token or condition range. The handler flattens `&&` conditions and let-chains, rejects then-blocks that already contain early exits or never-type behavior, determines the enclosing control-flow container, and constructs early-return/continue/break blocks from any else branch. It replaces the original conditional with guard statements followed by the original then-block contents. For `let` statements, it requires a plain let without existing let-else, infers a `TryEnum`, builds the happy pattern, and replaces the statement with `let PAT = expr else { early };`.

## Dependencies
This file depends on HIR semantics through `Semantics`, `RootDatabase`, inferred types, and `TryEnum`. It also uses `utils::{invert_boolean_expression, is_never_block}`, syntax factories, indentation helpers, `match_ast!`, and syntax-node ancestry to determine the surrounding function, closure, loop, or labeled block.

## Integration Points
The assist is registered as `AssistId::refactor_rewrite("convert_to_guarded_return")` for both supported syntactic forms. It integrates with rust-analyzer's type system to decide whether early returns should be `return`, `return None`, `break 'label value`, or `continue`.

## Risks
This is a high-semantic-risk assist because it changes control-flow shape. Correctness depends on accurately identifying tail-position if expressions, never else branches, enclosing containers, unit versus non-unit return contexts, and `Option` return types. Let-chain flattening must preserve condition order. Existing else branches with value tails require careful conversion into early expressions.

## Test/Build Signals
Tests cover function and closure contexts, `Option` returns, `if let` and `Result` patterns, else blocks with values, never else branches, loops and labeled blocks, let-chain cases, rejection when cursor is outside the condition, rejection of early then-blocks, and let-statement conversion to let-else.
