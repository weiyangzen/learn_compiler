# Research: sources/rust/src/tools/rust-analyzer/crates/hir/src/symbols.rs

## Purpose
This file implements file-level symbol extraction for rust-analyzer HIR. It turns module definitions, imports, associated items, enum variants, crate roots, and selected nested block modules into compact `FileSymbol` records suitable for symbol indexes, completion, and navigation-like consumers.

## Important APIs/Data Structures
`FileSymbol<'db>` is the indexed unit: it stores an interned name, `ModuleDef`, `DeclarationLocation`, optional container name, alias/import/associated flags, and `Complete` suppression metadata. `DeclarationLocation` stores the HIR file plus syntax pointers for the declaration and identifier. `SymbolCollector<'db>` owns the collection state, including a deduplicating `FxIndexSet<FileSymbol>`, a work stack of `SymbolCollectorWork`, current container context, and the public-only mode.

## Control Flow
`SymbolCollector::new_module` constructs a collector, calls `collect`, then returns `finish`. `collect` seeds the work stack with a root `Module`, and `do_work` processes each module under an optional parent container. `collect_from_module` walks the module scope by impls, types, macros, values, unnamed consts, and legacy macros. Declarations use `push_decl` or `push_module`; imports and extern crates build `DeclarationLocation` from use trees or extern crate syntax. Function/const/static bodies enqueue block modules unless public-only collection is active. Traits and impls switch container names while pushing associated items.

## Dependencies
The collector depends on `hir_def` for def maps, IDs, lookup/source traits, visibility, item scopes, and signatures; `hir_ty` for display and HIR database access; `syntax` for stable syntax pointers; `intern::Symbol`; and `base_db::FxIndexSet`/`rustc_hash::FxHashMap`.

## Integration Points
The public entry points are `SymbolCollector::new`, `new_module`, `collect`, `push_crate_root`, and `finish`. `DeclarationLocation::syntax` reconnects indexed pointers to parsed or expanded syntax through `Semantics`. The resulting symbols integrate with crate/module symbol indexing, completion filtering via `Complete`, doc aliases, and import-aware navigation.

## Risks
Visibility filtering must remain consistent with rust-analyzer name resolution; mismatches can leak private symbols into public indexes. Import handling is syntax-sensitive, especially explicit versus implicit module visibility, renamed imports, globs, and macro-generated use trees. Container-name tracking is stack-like and must be restored correctly around nested trait/impl/enum scopes. `Complete` handling for trait-level `doc(hidden)`/completion suppression must be propagated to associated items without suppressing unrelated impl members.

## Test/Build Signals
This file has no local `#[cfg(test)]` module. Build signals come from compiling `hir` against `hir_def`, `hir_ty`, and `syntax`, plus higher-level rust-analyzer symbol index, completion, and navigation tests that exercise `FileSymbol` contents, doc aliases, imports, and public-only collection.
