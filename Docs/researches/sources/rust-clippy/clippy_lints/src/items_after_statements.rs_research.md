# Research: sources/rust-clippy/clippy_lints/src/items_after_statements.rs

## Purpose
`items_after_statements.rs` implements `ITEMS_AFTER_STATEMENTS`. It reports block-local items declared after non-item statements, because items are in scope for the entire block while statements execute in order.

## Important APIs/data structures
The stateless `ItemsAfterStatements` late pass inspects HIR `Block` statements. It uses statement kind filtering and `span_lint_hir` to point at offending items.

## Control flow
`check_block` only runs on blocks with more than one statement. It skips leading item statements, then filters later item statements. Macro items are ignored, and linting stops when a later item has a different syntax context, which indicates macro-defined items. Before emitting, it lazily checks whether the entire block is from an external macro.

## Dependencies
The lint depends on HIR block/statement/item APIs, lint context source map access, syntax contexts, and diagnostic helpers.

## Integration points
`lib.rs` registers it as a late pass. It operates independently of type checking and complements module-ordering lints by focusing on item declarations inside blocks.

## Risks
Macro hygiene filtering is conservative and may miss confusing cases in generated code. It intentionally ignores macro item declarations because macros can only see earlier locals.

## Test/build signals
Tests should cover block-local functions/types after statements, leading items, macro item definitions, external macro blocks, and mixed syntax contexts. Build risks are HIR statement kind and syntax context API changes.
