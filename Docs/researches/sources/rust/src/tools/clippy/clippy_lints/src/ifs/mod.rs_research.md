# Research: sources/rust/src/tools/clippy/clippy_lints/src/ifs/mod.rs

## Purpose
This module declares and dispatches the copy/paste-style if-chain lints: shared branch code, identical then/else blocks, repeated conditions, and repeated function calls in conditions.

## Important APIs/Data Structures
`CopyAndPaste<'tcx>` is the late lint pass and stores an `InteriorMut` cache configured from `Conf::ignore_interior_mutability`. It declares `BRANCHES_SHARING_CODE`, `IF_SAME_THEN_ELSE`, `IFS_SAME_COND`, and `SAME_FUNCTIONS_IN_IF_CONDITION`.

## Control Flow
`check_expr` only processes non-expanded top-level `if` expressions that are not else clauses. It converts the chain into `conds` and `blocks` via `if_sequence`, then runs condition equality checks, function-call similarity checks, and identical-block checks. If all blocks are not identical and there is a final else block, it runs the shared-code extraction lint.

## Dependencies
The module depends on `clippy_utils::if_sequence`, `is_else_clause`, `is_lint_allowed`, `InteriorMut`, rustc HIR expression kinds, and the sibling modules under `ifs/`.

## Integration Points
This pass centralizes if-chain analysis so sibling lints share the same normalized condition/block lists. It respects local lint allowances for `IF_SAME_THEN_ELSE` before deciding whether to continue into `BRANCHES_SHARING_CODE`.

## Risks
Because multiple lints inspect the same chain, suppression and ordering affect which diagnostics appear. The pass deliberately avoids macro-expanded and nested else-clause expressions to reduce duplicate or unstable diagnostics.

## Test/Build Signals
Tests should cover if/else-if/else chains, nested if expressions, macro-expanded ifs, allowed identical-block lint, interior mutability in method-call conditions, and chains without a final else block.
