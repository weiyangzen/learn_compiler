# Research: sources/rust/src/tools/rust-analyzer/crates/span/src/ast_id.rs

## Purpose
This file creates stable per-file AST IDs for significant syntax nodes. The goal is to preserve incremental query cache keys when item positions shift but their identity, name, or parent remains stable.

## Important APIs and Data Structures
`ErasedFileAstId` packs hash, collision index, and kind into a `u32`. `FileAstId<N>` is the typed wrapper. `AstIdNode` marks syntax nodes eligible for IDs. `AstIdMap` maps `SyntaxNodePtr` to IDs and IDs back to pointers using an arena plus hash tables.

## Control Flow
`AstIdMap::from_source` walks a root syntax node breadth-first, allocates the root ID, detects eligible item/macro/use/impl/block nodes, creates hashed IDs through `ErasedAstIdNextIndexMap`, and fills pointer and ID lookup tables. Blocks are allocated only when they contain items. Lookup APIs convert typed AST pointers to IDs and recover pointers from IDs.

## Dependencies
It depends on `syntax` AST types and traversal, `la_arena`, `rustc_hash`, `hashbrown`, standard hashing, and constants re-exported by `span::lib`.

## Integration Points
The IDs anchor spans, macro calls, item definitions, and query keys across rust-analyzer. Special marker IDs are used for root spans, fixup spans, and no-downmap spans, including proc-macro server compatibility.

## Risks
ID stability is critical; changing hash inputs, traversal order, or parent handling can invalidate large parts of the incremental database. The packed 16-bit hash and 11-bit index handle collisions but can theoretically exhaust. Async drop offloads large map destruction to a background thread, which adds global thread behavior.

## Test/Build Signals
Unit tests check that all relevant nodes get reversible IDs, different names and parents get different hashes, and item-free blocks have no ID. Compile-time assertions verify bit packing.
