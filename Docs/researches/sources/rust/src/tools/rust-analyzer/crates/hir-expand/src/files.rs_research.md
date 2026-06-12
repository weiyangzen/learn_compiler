# Research: sources/rust/src/tools/rust-analyzer/crates/hir-expand/src/files.rs

## Purpose
This file defines generic wrappers for values that live in real files, macro expansion files, or either kind of HIR file. It provides stable AST IDs, file/range/position types, syntax accessors, and upmapping helpers that map macro-expanded syntax back to original source ranges.

## Important APIs/Data Structures
- `InFileWrapper<FileKind, T>` is the generic carrier for a value plus file ID.
- Type aliases include `InFile<T>`, `InMacroFile<T>`, `InRealFile<T>`, `HirFilePosition`, `MacroFilePosition`, `FilePosition`, `HirFileRange`, `MacroFileRange`, and `FileRange`.
- `AstId<N>` is an `InFile<FileAstId<N>>`, stable across reparses and usable as a Salsa key/value.
- `ErasedAstId` stores erased AST IDs with similar range/pointer helpers.
- `FileIdToSyntax` abstracts how to fetch syntax for `EditionedFileId`, `MacroCallId`, and `HirFileId`.
- Mapping helpers include `original_file_range_rooted`, `original_file_range_with_macro_call_input`, `original_syntax_node_rooted`, `original_file_range_opt`, `upmap_once`, `original_node_file_range*`, and `original_ast_node_rooted`.

## Control Flow
Most methods are small transformations over wrapper types: `new`, `map`, `with_value`, `as_ref`, `borrow`, `cloned`, and transpose helpers preserve file identity while changing the value. AST ID methods use `ExpandDatabase::ast_id_map` plus `parse_or_expand` to recover pointers or nodes. Syntax access dispatches by file kind: real files parse directly, macro files use `parse_macro_expansion`, and HIR files use `parse_or_expand`. Original-range mapping checks whether the value is already in a real file; for macro files it consults expansion span maps and falls back to the macro call range when full upmapping is unavailable.

## Dependencies
The file depends on `span` file/AST ID types and `SyntaxContext`, `syntax` AST/pointer/token/range types, `either`, local `EditionedFileId`, `HirFileId`, `MacroCallId`, `MacroKind`, the `ExpandDatabase`, and mapping utilities such as `map_node_range_up`, `map_node_range_up_rooted`, and `span_for_offset`.

## Integration Points
Many `hir-expand` and higher HIR APIs use these wrappers to avoid losing file identity. `db.rs` returns syntax and span maps consumed here. Attribute and derive macro workflows use rooted original-node mapping to recover source AST nodes from expanded files. Diagnostic, navigation, completion, and IDE layers rely on these upmapping methods to present source locations rather than macro file locations.

## Risks
Upmapping through macros is inherently partial. Several methods fall back to the whole macro call or return `None`, and callers must choose the right method for diagnostics versus precise source mapping. `original_ast_node_rooted` uses a heuristic over covering ancestors and is documented as brittle. Attribute-expanded files are special because the input item is available; other macro kinds cannot recover original nodes as precisely. Ignoring `SyntaxContext` from span mapping can preserve old behavior but may lose hygiene detail.

## Test/Build Signals
There are no local tests. Good signals are navigation/diagnostic tests involving macro expansions, attribute macros, derives, token upmapping, and fallback ranges. Compile-time checks catch changes to file ID and AST pointer APIs.
