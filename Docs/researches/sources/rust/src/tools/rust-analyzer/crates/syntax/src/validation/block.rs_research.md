# Research: sources/rust/src/tools/rust-analyzer/crates/syntax/src/validation/block.rs

## Purpose
Validates block expressions for illegal inner attributes in positions where blocks cannot accept them.

## Important APIs/data structures
`validate_block_expr(block, errors)` takes an `ast::BlockExpr` and appends `SyntaxError`s for inner attributes from the statement list.

## Control flow
The function allows blocks under `FN`, `EXPR_STMT`, `STMT_LIST`, and `MACRO_STMTS`. Other parent contexts are scanned for inner attrs, and each inner attr gets a diagnostic range.

## Dependencies
Uses `SyntaxError`, syntax kind constants, `ast::BlockExpr`, `AstNode`, and `HasAttrs`.

## Integration points
Called from `validation.rs` for every block expression. Fixture `0031_block_inner_attrs.rs` exercises this rule.

## Risks
The parent-kind allowlist defines the semantic boundary. New allowed contexts require explicit updates.

## Test/build signals
Covered by parser validation fixture tests and expected `.rast` output.
