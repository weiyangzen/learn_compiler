# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/file_structure.rs

## Purpose
This module builds a tree-like outline of symbols and regions in a Rust source file for breadcrumbs, fuzzy file-symbol search, and outline views.

## Important APIs/Data Structures
- `StructureNode` stores parent index, label, navigation range, full node range, kind, optional detail, and deprecation flag.
- `StructureNodeKind` wraps `SymbolKind` or represents `ExternBlock`/`Region`.
- `FileStructureConfig` currently controls whether local `let` bindings are included.
- `file_structure(file, config)` is the main entry point.

## Control Flow
The function walks the syntax tree with tokens in preorder. On entering a node/token that maps to a structure item, it assigns the current stack top as parent, pushes the new node index, and records it. On leaving the same kind of structure item, it pops the stack. `structure_node` handles Rust AST declarations and `let` statements; `structure_token` recognizes `// region:` comments.

## Dependencies
It depends on `ide_db::SymbolKind`, syntax AST traits (`HasName`, `HasAttrs`, `HasGenericParams`), source-file preorder traversal, text ranges, and `match_ast`.

## Integration Points
The module is used by the IDE file-structure APIs for editor outline and symbol search. It emits syntax-only data, so callers do not need HIR resolution for basic file outlines.

## Risks
Because this is syntax-based, labels/details can preserve raw syntax oddities. Parent tracking calls `structure_node`/`structure_token` on leave again, so adding expensive or stateful detection would be risky. Detail formatting collapses whitespace manually and may change display strings for complex signatures.

## Test/Build Signals
In-file expect tests cover negative trait impl labels, nested modules and functions, generic/return detail strings, enums/variants, deprecated attributes, region comments, locals with and without exclusion, extern blocks, fields, impls, and structure parent indices. Focused signal: `cargo test -p ide file_structure`.
