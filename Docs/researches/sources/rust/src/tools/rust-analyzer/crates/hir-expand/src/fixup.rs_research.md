# Research: sources/rust/src/tools/rust-analyzer/crates/hir-expand/src/fixup.rs

## Purpose
This file makes attribute macro input robust while users are editing incomplete Rust code. It computes temporary syntax repairs before token-tree lowering, marks fake tokens with special spans, and provides reversal logic so macro outputs do not leak synthetic fixup tokens.

## Important APIs/Data Structures
- `SyntaxFixups` contains appended leaves, removed syntax elements, and `SyntaxFixupUndoInfo`.
- `SyntaxFixupUndoInfo` stores original token trees for syntax nodes that were replaced wholesale.
- `fixup_syntax` computes repairs for a syntax node under a span map and doc-comment mode.
- `reverse_fixups` and `reverse_fixups_` remove fake tokens and restore replaced original subtrees after expansion.
- `FIXUP_DUMMY_AST_ID`, `FIXUP_DUMMY_RANGE`, and `FIXUP_DUMMY_RANGE_END` encode fake-token and replaced-node markers into spans.

## Control Flow
`fixup_syntax` walks the input syntax preorder. If an expression node contains syntax errors that can be handled, it removes the whole node, stores its original token tree in undo info, and appends a synthetic `__ra_fixup` identifier whose span indexes the stored original. For common incomplete constructs, it appends minimal tokens: missing field names, semicolons, if/while/match conditions, loop bodies, for patterns/iterables/bodies, record field expressions, path segments, and closure bodies. `reverse_fixups` later scans a token tree with `transform_tt`: fake tokens without stored originals are removed, fake replacement tokens are substituted with their original token trees, and subtrees with fake delimiter spans are removed.

## Dependencies
The module depends on interned symbols, rustc hash maps/sets, span markers, syntax AST and traversal APIs, `syntax_bridge`, local `SpanMap`, local token-tree types, and `tt::transform_tt`. The tests depend on `expect_test`, parser entry points, and real span maps.

## Integration Points
`cfg_process.rs` calls `fixup_syntax` before converting attribute/derive macro input into token trees and passes append/remove maps to `syntax_node_to_token_tree_modified`. `db.rs` calls `reverse_fixups` after attribute builtin and proc macro expansion so repaired inputs do not pollute final expansion tokens. The span markers coordinate with span mapping and token transformation logic.

## Risks
The repairs must produce syntactically valid token trees without pretending to be real user tokens. If fake spans leak into final output, diagnostics and mapping can become invalid. Whole-node replacement relies on an index stored in a fake span range; corrupt indices would panic or restore the wrong subtree. Fixup coverage is necessarily heuristic and focused on common typing states, so new syntax forms may need explicit handling. Removing delimiter subtrees with fake spans can drop proc macro-copied fake delimiters by design.

## Test/Build Signals
This file has a substantial local test module. Tests parse incomplete snippets, apply fixups, assert the fixed token-tree text, verify the fixed tree parses without syntax errors, ensure braces are represented as delimiters rather than punct leaves, reverse fixups, and compare the reversed tree structurally with the original token tree. Covered cases include incomplete `for`, `match`, field access, `let`, `if`, `while`, `loop`, paths, record fields, argument lists, closures, and regression cases.
