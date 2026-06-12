# Research: sources/rust/compiler/rustc_passes/src/lang_items.rs

## Purpose
This file collects language items, which are compiler-recognized definitions representing intrinsic language concepts such as operator traits, marker traits, panic handlers, and compiler-called functions.

## Important APIs/data structures
`LanguageItemCollector` owns the accumulating `LanguageItems`, `TyCtxt`, AST lowering resolver, local item-span map, and current parent item. `Duplicate` classifies duplicate lang item diagnostics. `extract_ast` finds `#[lang = "..."]` and maps `#[panic_handler]` to `panic_impl`. The provider is `get_lang_items`.

## Control flow
`get_lang_items` borrows the resolver and AST crate, collects lang items from used upstream crates via `tcx.defined_lang_items`, then visits the local AST. During AST visiting, each item, variant, and associated item is mapped to a `Target`. `check_for_lang` extracts a lang item attribute, validates that the known `LangItem` supports that target, and calls `collect_item_extended`. Extended collection checks generic arity requirements, rejects lang items in stable dylibs, and then calls `collect_item`. Duplicate detection compares against already collected definitions and emits fatal `DuplicateLangItem`. After local collection, `weak_lang_items::check_crate` records and verifies weak requirements.

## Dependencies
The file depends on AST visitors, resolver owner maps, HIR lang item metadata, crate metadata for upstream lang items, crate types, spans, symbols, diagnostics from `errors.rs`, and `weak_lang_items`.

## Integration points
`provide` installs `providers.get_lang_items`. Many later compiler phases query `tcx.lang_items()` to find required definitions. The collector bridges AST attributes to stable `DefId`s before HIR-only passes rely on lang item identity.

## Risks
Lang item collection is fatal on duplicates because recovery would be unsound. Target classification and generic counting must track new AST item kinds, associated item kinds, and lang item requirements. Parent generics are included for associated items, so incorrect parent tracking can cause false E0718 errors.

## Test/build signals
UI tests cover duplicate lang items, wrong target, wrong generic count, panic handler aliases, weak lang items, and stable dylib restrictions. Build signals include successful resolver owner lookups and full lang item availability for core/std bootstrap crates.
