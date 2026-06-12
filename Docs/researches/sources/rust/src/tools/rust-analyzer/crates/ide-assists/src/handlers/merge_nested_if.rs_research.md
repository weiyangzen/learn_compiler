# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/merge_nested_if.rs

## Purpose
This handler implements `merge_nested_if`, transforming `if x { if y { A } }` into `if x && y { A }`. It targets nested if expressions with no else branches and no intervening statements.

## Important APIs/Data Structures
- `merge_nested_if(acc, ctx)` is the assist entry point.
- `has_logic_op_or` detects whether a condition is a binary logical-or expression that needs parentheses before being combined with `&&`.
- `AstNodeEdit::dedent` adjusts the nested then branch after it replaces the outer then branch.

## Control Flow
The assist requires the cursor selection to be within an `if` keyword. It rejects an outer `if` with an else branch. It then requires the outer then branch to have no statements and a tail expression that is itself an `if`. The nested if must also have no else branch. Once both conditions and the nested then branch are available, the assist is registered.

The edit renders both conditions as text, parenthesizing either one if it contains a top-level logical `||`. It replaces the outer condition range with `outer && nested`, then replaces the outer then branch with the nested then branch dedented by one level.

## Dependencies
The file depends on syntax token lookup, AST if-expression/block APIs, binary operator classification, AST edit indentation helpers, and assist registration.

## Integration Points
The assist uses `AssistId::refactor_rewrite("merge_nested_if")` and performs local current-file text/AST replacement. It is complementary to `invert_if` as another control-flow rewrite assist.

## Risks
Only nested ifs in tail-expression position are supported; any statement before the nested if disables the assist. The logical-or detection checks only the top-level expression node and does not deeply inspect nested expressions. The condition strings are text-based, so comments or unusual formatting inside conditions are preserved only as source text.

## Test/Build Signals
Tests cover basic merging, rejection with outer or inner else branches, rejection when the cursor is not on `if`, parenthesizing `||` conditions, and indentation of the resulting body.
