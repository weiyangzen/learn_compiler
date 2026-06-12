# Research: sources/rust/compiler/rustc_metadata/src/rmeta/decoder/cstore_impl.rs

## Purpose

This file connects decoded `rmeta` data to rustc's crate store and extern query provider interfaces. It turns `CrateMetadata` helper methods into `ExternProviders`, installs local crate-store query hooks, exposes untracked `CStore` operations for callers that need direct metadata access, and implements the `CrateStore` trait for metadata-backed crates.

In practice, this is the adapter layer between "metadata can be decoded" and "rustc queries can ask normal questions about upstream crates."

## Important APIs and data structures

`ProcessQueryValue<'tcx, T>` normalizes decoded table results into the exact query return type. Implementations cover direct values, `EarlyBinder`, required `Option<T>` values, arena-allocated values, `Result<Option<T>, E>`, slice allocation from `DecodeIterator`, optional slices, and conversion from serialized `Deprecation` into `DeprecationEntry`.

`provide_one!` generates one extern query provider. It profiles the decode entry, destructures the query key with `IntoArgs`, asserts the query is external, registers a crate-hash dependency for incremental correctness, retrieves `CrateMetadata` from `CStore`, and runs the table decode or custom computation.

`provide!` declares the full extern provider set and writes it into `ExternProviders`.

`IntoArgs` adapts heterogeneous query keys into a primary `DefId` plus optional secondary argument. Implementations cover `DefId`, `CrateNum`, `(CrateNum, DefId)`, `ty::InstanceKind`, and `(CrateNum, SimplifiedType)`.

The `impl CStore` block exposes direct operations such as constructor lookup, macro loading, def-span/def-kind lookup, ambiguous module child iteration, proc-macro quoted span lookup, recursive used-crate marking, and extern-crate diagnostic propagation.

`impl CrateStore for CStore` provides object-safe crate-store access to crate names, stable crate IDs, def keys, def paths, and def-path hashes.

## Control flow

Extern query setup begins at `provide`, which first calls `provide_cstore_hooks`, then fills local query providers that consult `CStore` or collect local crate metadata, and finally calls the macro-generated `provide_extern`.

For table-backed extern queries, `provide_one!` obtains the upstream `CrateMetadata` and reads `cdata.root.tables.<query>.get(cdata, def_id.index)`. Lazy values are decoded with `(cdata, tcx)`, then `process_decoded` converts the result into the query's `ProvidedValue`.

For direct table queries, the provider reads an already stored table value and skips lazy decoding. For defaulted array tables, it treats default entries as empty slices and otherwise arena-allocates decoded iterator output.

Custom query providers call `CrateMetadata` methods for behavior that needs post-processing: ADT construction, visibility ID mapping, module children, implementations of a trait, native libraries, exported symbols, diagnostic items, doc links, macro data, and crate-level flags.

`CStore::load_macro_untracked` branches on proc-macro crates. Proc macros are converted into `LoadedMacro::ProcMacro` through `CrateMetadata::load_proc_macro`; declarative macros are reconstructed from macro body, ident, attributes, span, and edition.

`set_used_recursively` and `update_transitive_extern_crate_diagnostics` temporarily move `cnum_map` out of a mutable `CrateMetadata` to avoid borrow conflicts while recursing into dependencies, then restore it.

`provide_cstore_hooks` installs stable hash hooks for def-path-hash lookup, expansion-hash lookup, and explicit source-file import. These hooks call back into `CrateMetadata` through `CStore`.

## Dependencies

The file depends on `rustc_middle::queries::ExternProviders` and `rustc_middle::util::Providers` for query registration. It also relies on query-associated `Key` and `ProvidedValue` types generated in `rustc_middle::queries`.

It uses `CrateMetadata` methods from `decoder.rs` for nearly all actual data retrieval. It depends on `DecodeIterator`, `Decodable`, and `IsDefault` to adapt lazy metadata into query values.

It integrates with `crate::creader::CStore` and `LoadedMacro`, `rustc_session::cstore::CrateStore`, and local collection modules `native_libs`, `foreign_modules`, and `eii`.

The visible-parent query depends on `module_children`, `is_doc_hidden`, extern-crate diagnostics, and `DefIdMap` traversal to choose diagnostic paths across all loaded crates.

## Integration points

`pub(in crate::rmeta) fn provide` is called by `decoder::provide`, then by `rmeta::provide`, to install all decoder-side query providers into the compiler provider tables.

The generated extern providers are the main way downstream compiler phases read metadata for upstream definitions. They cover type information, predicates, MIR, ADTs, associated items, stability, lang/diagnostic items, trait impls, exported symbols, crate flags, and documentation link data.

The local `Providers` entries connect crate-store state to ordinary queries such as `crates`, `used_crates`, `duplicate_crate_names`, `visible_parent_map`, allocator queries, native library queries, dependency formats, and postorder crate dependencies.

The `CrateStore` implementation is the stable interface used by other compiler components needing def-path information without going through ordinary query providers.

## Risks

The macro-generated providers rely on query names matching table names and on return-type adaptation through `ProcessQueryValue`. A query signature change can compile in surprising ways if the wrong adapter implementation is selected, or fail with hard-to-read macro errors.

Every extern query except `crate_hash` deliberately registers a dependency on `crate_hash`. Omitting that for a new provider could break incremental recompilation invalidation.

Many providers panic on absent table data. The corresponding encoder predicates and table writes must remain synchronized with query expectations.

The `deduced_param_attrs` provider has an inline FIXME noting sketchy encoding conditions: metadata may omit it unless optimizing, doing codegen, and not using incremental compilation. Consumers must tolerate default empty output.

Recursive mutation in `set_used_recursively` and diagnostic propagation depends on restoring `cnum_map` after recursion. Any early-exit change would need to preserve that invariant.

## Test/build signals

Successful compilation of downstream crates with diverse upstream metadata validates most generated extern providers. Tests should include trait impl lookup, associated items, generic predicates, ADTs, exported symbols, proc macros, native libraries, foreign modules, and rustdoc/doc-link behavior.

Incremental compilation is a key signal because providers register crate-hash dependencies and hooks resolve stable def-path and expansion hashes.

Diagnostics involving visible paths and `#[doc(hidden)]` reexports exercise `visible_parent_map`, `is_doc_hidden`, module children, and fallback-map logic.

Proc-macro tests exercise `load_macro_untracked`, proc-macro quoted spans, and the reduced metadata shape used for proc-macro crates.
