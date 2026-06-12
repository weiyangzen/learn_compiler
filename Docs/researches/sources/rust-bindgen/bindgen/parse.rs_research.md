# Research: sources/rust-bindgen/bindgen/parse.rs

## Purpose
This file defines common parsing control-flow types for translating Clang cursors into bindgen's intermediate representation.

## Important APIs/data structures
`ParseError` is not a fatal error type; it encodes traversal decisions with `Recurse` and `Continue`. `ParseResult<T>` distinguishes an existing item via `AlreadyResolved(ItemId)` from a newly parsed item via `New(T, Option<clang::Cursor>)`. `ClangSubItemParser` is the trait implemented by IR sub-items that can parse themselves from a `clang::Cursor`.

## Control flow
AST walkers call `ClangSubItemParser::parse(cursor, context)`. Implementations can return an already-known `ItemId`, return a newly parsed sub-item and optional declaration cursor, or instruct the caller to recurse into children or continue to siblings.

## Dependencies
The file depends only on `crate::clang` and `crate::ir::context::{BindgenContext, ItemId}`.

## Integration points
This is a shared contract for parsing modules that operate over Clang AST cursors and populate `BindgenContext`. It is most relevant to IR item parsers that need consistent traversal signaling.

## Risks
Because `ParseError` carries traversal semantics, treating it like an ordinary failure would skip valid AST regions or recurse incorrectly. `AlreadyResolved` assumes the context owns the referenced item.

## Test/build signals
Build failures surface when parser implementations no longer satisfy this trait. Behavioral signals are bindgen parsing and generated-output tests that exercise duplicate declarations, nested cursors, and recursive AST traversal.
