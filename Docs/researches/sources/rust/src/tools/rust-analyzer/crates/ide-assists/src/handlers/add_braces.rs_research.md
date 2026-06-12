# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/add_braces.rs

## Purpose
This handler adds block braces around expression bodies in closure bodies, match arm expressions, and assignment-like initializers. It converts compact expressions into block expressions while preserving indentation.

## Important APIs/Data Structures
The main API is `add_braces(acc, ctx)`. `ParentType` classifies the context as `MatchArmExpr`, `ClosureExpr`, or `Assignment`. `get_replacement_node` finds the target expression and rejects existing block expressions.

## Control Flow
The handler first calls `get_replacement_node`. If the cursor is on an `=` token, it inspects the token parent and supports `let` statements, let expressions, binary assignment RHS, statics, and consts. Otherwise it looks for a match arm or closure expression at the offset. The edit creates a new block expression using `SyntaxFactory`, resets and increases the target expression indent, wraps it, then replaces the original expression.

## Dependencies
It depends on `syntax` AST types, token macros, `match_ast`, `AstNodeEdit` indentation helpers, and local `AssistContext`, `AssistId`, and `Assists`.

## Integration Points
The assist registers `AssistId::refactor_rewrite("add_braces")` with labels tailored to the parent type. It integrates with source edits through `builder.make_editor` and writes edits for `ctx.vfs_file_id()`.

## Risks
Applicability is syntax-driven and centered on offset/token placement; nested expressions near `=` tokens may be ambiguous. Formatting depends on `reset_indent`, `indent`, and the original expression indent level. It intentionally skips expressions already represented as block expressions.

## Test/Build Signals
The local test module uses `check_assist` and `check_assist_not_applicable`. Coverage includes closures, match arms, assignments, const/static bodies, indentation behavior, and non-applicability for existing blocks or unsupported cursor locations.
