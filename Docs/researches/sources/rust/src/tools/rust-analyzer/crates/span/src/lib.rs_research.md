# Research: sources/rust/src/tools/rust-analyzer/crates/span/src/lib.rs

## Purpose
This is the public root of the `span` crate. It defines core span types, edition-aware file IDs, and lightweight HIR/macro file identifiers, while re-exporting AST ID, hygiene, and span-map modules.

## Important APIs and Data Structures
`Span` stores a relative `TextRange`, `SpanAnchor`, and `SyntaxContext`. `SpanAnchor` combines `EditionedFileId` and `ErasedFileAstId`. `EditionedFileId` packs a `FileId` and `Edition` into a `u32`. `HirFileId` and `MacroCallId` wrap salsa IDs.

## Control Flow
`Span::cover` merges same-anchor ranges. `Span::join` handles fixup markers, differing anchors via callback, and differing contexts by preferring non-root context where possible. `EditionedFileId` constructors pack file ID and edition bits, and accessors unpack them.

## Dependencies
It depends on local `ast_id`, `hygiene`, and `map` modules, plus `syntax::Edition`, `text_size`, `vfs::FileId`, and optional `salsa`.

## Integration Points
The types are consumed across rust-analyzer for diagnostics, macro mapping, source navigation, and incremental analysis. `Span` is the common payload tying source positions to macro and hygiene information.

## Risks
Bit layout in `EditionedFileId` reserves high bits for `HirFileId`; changing masks is compatibility-sensitive. `Span::join` intentionally has fallback behavior for unmergeable contexts/anchors that can affect source mapping precision.

## Test/Build Signals
Compile-time assertions validate `EditionedFileId` masks. Downstream compile and macro/source mapping tests validate behavior more than this root file's own tests.
