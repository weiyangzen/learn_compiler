# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/pull_assignment_up.rs

## Purpose
Implements `pull_assignment_up`, a refactor that converts equivalent assignments in all branches of an `if` or `match` into one assignment whose right-hand side is the conditional expression.

## Important APIs/data structures
- `pull_assignment_up(acc, ctx)` is the assist entry point.
- `AssignmentsCollector` stores the semantic context, common left-hand side, and discovered `(assignment, rhs)` pairs.
- `AssignmentsCollector::collect_if`, `collect_match`, `collect_block`, and `collect_expr` validate branch shape.
- `is_equivalent(sema, expr0, expr1)` compares assignment targets using HIR resolution for paths and fields and recursive comparison for dereferences.
- `SyntaxEditor`, `find_node_at_range`, and syntax factory APIs perform branch-local rewrites and final assignment construction.
- `either::Either` supports accepting `ast::IfExpr` or `ast::MatchExpr`.

## Control flow
1. Finds an assignment binary expression at the cursor and rejects compound or non-assignment operators.
2. Initializes a collector with the assignment left-hand side.
3. Finds the surrounding `if` or `match`; for nested if expressions it climbs to the outermost if in the chain.
4. Requires every branch or arm body to end in an equivalent assignment.
5. Rejects if the target conditional expression is embedded in another binary expression or let statement.
6. Builds a temporary edited version of the conditional where each branch assignment statement is replaced by its RHS expression.
7. Registers an assist replacing the original conditional with `lhs = <edited conditional>;`.

## Dependencies
- Depends on HIR semantic resolution for path, field, and deref equivalence.
- Depends on syntax-editor range remapping to edit within a temporary target subtree.
- Uses syntax factory support for assignment expressions and expression statements.

## Integration points
- Registered as `AssistId::refactor_extract("pull_assignment_up")`.
- Integrates with source changes by editing only the current file.
- Branch validation is localized in `AssignmentsCollector`, making this handler a reusable pattern for conditional branch normalization.

## Risks
- The assist requires every branch to assign to the same semantic target; missing branches or extra statements cause non-applicability.
- LHS semantic equivalence is limited to paths, fields, and deref chains.
- The transformed assignment statement must remain valid in the parent context; the handler rejects some parent shapes but may require further guards if new expression contexts are supported.
- Formatting depends on syntax factory output and branch replacement preserving subtree layout.

## Test/build signals
- Tests cover if/else, chained if, match arms, field assignments, deref assignments, missing branches, non-equivalent assignments, compound assignments, parent-context rejection, and branch block shapes.
- Coverage markers document major rejection and special equivalence paths.
