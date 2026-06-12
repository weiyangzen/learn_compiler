# Research: sources/rust/compiler/rustc_middle/src/middle/exported_symbols.rs

## Purpose
This file describes symbols exported by a crate and the metadata needed by codegen and linking to determine symbol names, levels, and kinds.

## Important APIs/Data Structures
`SymbolExportLevel` distinguishes C-level exports from Rust-dylib-only exports. `is_below_threshold` checks whether a symbol passes an export threshold. `SymbolExportKind` classifies `Text`, `Data`, and `Tls`. `SymbolExportInfo` combines export level, kind, `used`, and `rustc_std_internal_symbol` flags. `ExportedSymbol<'tcx>` represents concrete symbol sources such as non-generic items, generic instances, drop glue, async drop glue shims, thread-local shims, and raw symbol names. `metadata_symbol_name` forms the crate metadata symbol name.

## Control Flow
`ExportedSymbol::symbol_name_for_local_instance` matches each symbol variant and builds the appropriate `ty::Instance` before asking `tcx.symbol_name`, except `NoDefId`, which already carries a symbol name. `metadata_symbol_name` formats the local crate name and stable crate id.

## Dependencies
The file depends on `TyCtxt`, `ty::Instance`, generic args, `Ty`, local crate ids, and rustc serialization/stable-hashing derives.

## Integration Points
Symbol export collection, codegen backends, metadata emission, dynamic library creation, LTO, and thread-local lowering consume these definitions. Drop glue and async drop glue variants integrate generated compiler shims into the same export pipeline as user items.

## Risks
Export thresholds must match crate-type semantics or symbols may be over- or under-exported. The symbol-name logic assumes local instantiation; using it for non-local instances would be wrong. Metadata symbol naming depends on stable crate ids to avoid collisions.

## Test/Build Signals
Link and codegen tests for cdylib, dylib, rlib, generic functions, drop glue, async drop glue, thread locals, `#[used]`, and metadata symbols provide coverage. Stable hashing and encoding derives support query and metadata validation.
