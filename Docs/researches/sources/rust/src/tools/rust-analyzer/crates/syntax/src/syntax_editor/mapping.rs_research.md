# Research: sources/rust/src/tools/rust-analyzer/crates/syntax/src/syntax_editor/mapping.rs

## Purpose
Maps syntax elements from input/generated subtrees to corresponding elements in replacement output so dependent edits and annotations survive parent replacements.

## Important APIs/data structures
`SyntaxMapping` stores entry parents and node-to-slot mappings. `SyntaxMappingBuilder` records mappings under one output parent. Main APIs are `upmap_child`, `upmap_child_element`, `upmap_node`, `upmap_element`, `merge`, `add_mapping`, `map_node`, `map_children`, and `finish`. `MissingMapping` reports failed mapping roots.

## Control flow
Upmapping climbs from a child to a mappable ancestor, follows mapping entries toward the output ancestor/root, and descends by child indices to recover the equivalent node or token.

## Dependencies
Depends on `SyntaxNode`, `SyntaxElement`, `rustc_hash::FxHashMap`, and `itertools::Itertools`.

## Integration points
`SyntaxFactory::with_mappings` produces mappings consumed by `syntax_editor/edit_algo.rs` for dependent edits and annotation propagation.

## Risks
Token mapping assumes child index and kind stability under the mapped parent. Missing mappings can become unreachable panics in dependent edit application.

## Test/build signals
Covered indirectly by syntax editor tests for dependent edits and annotations.
