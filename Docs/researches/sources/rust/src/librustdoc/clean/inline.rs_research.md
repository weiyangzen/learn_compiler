# Research: sources/rust/src/librustdoc/clean/inline.rs

## Purpose
This module inlines external documentation into the current rustdoc AST, primarily for public re-exports. It fetches non-local definitions, converts them into `clean::Item`s, records external paths, and builds related impls so re-exported APIs render as first-class documentation.

## Important APIs/data structures
Key entry points are `try_inline`, `try_inline_glob`, `build_impls`, `merge_attrs`, `build_impl`, `print_inlined_const`, and `record_extern_trait`. Helpers build clean forms of traits, trait aliases, structs, unions, enums, type aliases, modules, constants, statics, and macros. Important state comes from `DocContext`, `DefIdSet` visited tracking, `FxHashSet<(ItemType, Symbol)>` inlined-name tracking, and `clean::Item`/`clean::ItemKind`.

## Control flow
`try_inline` rejects local definitions, maps a `Res` by `DefKind`, records the external fully qualified name, builds impls where appropriate, and wraps the cleaned item with re-export visibility and inline statement metadata. Constructors and variants are deliberately handled specially to avoid duplicate or misleading output. `try_inline_glob` inlines module glob re-exports by filtering actual reexported children and deduplicating names. `build_impl` filters unreachable external trait/type impls, merges re-export attrs before original attrs, filters hidden trait items, cleans associated items and generics, and pushes the resulting impl item.

## Dependencies
The module depends on rustc HIR defs and attrs, metadata loading for macros, type context, simplified types for incoherent impl lookup, symbol/path utilities, tracing, and many `crate::clean` conversion helpers. It also depends on `CfgInfo` extraction from `clean/cfg.rs` when merging attributes.

## Integration points
Inlining integrates name resolution results with rustdoc's cleaned item graph. It is central to `pub use` documentation, glob import documentation, external trait caching, extern FQN recording for URL generation, and rendering inherited impls on re-exported types.

## Risks
Inlining must avoid recursion and duplicate output; the `visited`, `inlined`, and `inlined_names` sets are critical. Attribute merging changes both docs and cfg propagation, so re-export docs must remain ordered before source docs. Filtering compiler-internal and hidden items depends on stability and visibility queries. Macro path handling differs for macro_rules, macro 2.0, built-ins, and proc macros, making path regressions easy.

## Test/build signals
Rustdoc UI tests for re-exports, glob imports, external trait docs, inlined impls, cfg on reexports, hidden associated items, and macros are the main validation. Unit-level build failures usually indicate rustc API drift in HIR, metadata, or type context calls.
