# Research: sources/rust/src/tools/rust-analyzer/crates/syntax/src/ted.rs

## Purpose
Primitive mutable tree editor for direct rowan syntax splicing. Unsuffixed insertions add local whitespace; `_raw` variants insert exactly what they receive.

## Important APIs/data structures
Local `Element` accepts syntax elements, nodes, tokens, and references. `Position` represents first-child or after-element insertion. APIs include `insert`, `insert_raw`, `insert_all`, `insert_all_raw`, `remove`, `remove_all`, `remove_all_iter`, `replace`, `replace_with_many`, `replace_all`, `append_child`, `append_child_raw`, and `prepend_child`.

## Control flow
Insertions compute optional whitespace before/after, then splice children at parent/index. Removal detaches one element or replaces a range with an empty list. Replacement splices a range under the common parent.

## Dependencies
Uses parser token macro `T`, rowan `TextSize`, syntax types, AST casting, `IndentLevel`, and `ast::make` token factories.

## Integration points
Lower-level editing utility for immediate mutation, contrasting with deferred `SyntaxEditor`.

## Risks
No global conflict detection exists. Whitespace heuristics are local. Range operations assume compatible parent/index relationships.

## Test/build signals
No local tests; downstream edit and assist tests are the likely regression signals.
