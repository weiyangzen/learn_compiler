# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/item_scope.rs

## Purpose
`item_scope.rs` models the names visible in a module or block scope after name resolution has collected declarations, imports, macros, impls, extern blocks, and unresolved names. It is the bridge between low-level definition IDs and higher-level namespace queries: callers can ask what type, value, or macro a name resolves to, iterate declarations, follow import chains, dump scopes for tests, and update visibility after glob-import resolution.

## Important APIs and Data Structures
`ItemScope` stores three normal namespaces (`types`, `values`, `macros`) keyed by `Name`, plus `unresolved` names and declaration side lists such as `declarations`, `impls`, `builtin_derive_impls`, `extern_blocks`, `unnamed_consts`, `use_decls`, and `extern_crate_decls`.

`ImportId`, `GlobId`, `ImportOrGlob`, `ImportOrExternCrate`, and `ImportOrDef` preserve how a visible name arrived in the scope. The `use_imports_types`, `use_imports_values`, and `use_imports_macros` maps let `fully_resolve_import` chase import-to-import chains back to final definitions.

`PerNsGlobImports` tracks which names were introduced by glob imports in each namespace so explicit imports or local declarations can shadow them correctly. `BUILTIN_SCOPE` provides primitive builtin types as a lazily initialized scope fragment. `ItemInNs` names a definition in exactly one namespace and supports module/crate lookup.

Key methods include `entries`, `get`, `type_`, `makro`, `resolutions`, `imports`, `fully_resolve_import`, `push_res_with_import`, `declare`, `define_impl`, `define_legacy_macro`, macro-invocation recording methods, `censor_non_proc_macros`, `dump`, and temporary visibility/definition update helpers.

## Control Flow
Name collection code populates an `ItemScope` by calling declaration methods for local definitions, `push_res_with_import` for resolved names, and macro/derive recording methods as expansions are scheduled. `push_res_with_import` is the core mutation point: for each namespace present in a `PerNs`, it inserts into vacant entries, records import provenance, marks glob-imported entries, and lets non-glob imports replace prior glob entries.

Resolution reads are namespace-aware. `get` returns a `PerNs` without legacy textual macros, while `legacy_macros` and `get_legacy_macro` expose those separately because unqualified macro lookup checks textual scope before normal module-scoped macros. `fully_resolve_import` independently follows macro, type, and value import provenance through the defining module's scope until it reaches a definition or cannot continue.

Debug/test flow uses `dump`, which sorts `resolutions`, prints namespace membership and import provenance, and appends legacy macros visible at the end of the scope.

## Dependencies
The file depends heavily on `hir_expand` IDs and names, `ModuleDefId`/`MacroId`/item IDs from `lib.rs`, `PerNs` namespace containers, `Visibility`, `DefDatabase`, and `Lookup` to move between interned IDs and module scopes. It uses `IndexMap` ordering, `FxHashMap`/`FxHashSet`, `SmallVec`, `ThinVec`, and `Edition`-aware name display.

## Integration Points
`nameres`/`DefCollector` writes scopes during crate and block definition-map construction. Resolvers and HIR APIs read `ItemScope` to resolve paths, enumerate visible traits, collect impls, inspect macro calls, and produce diagnostics. `lang_item.rs` scans `module_data.scope.declarations()` and `inherent_impls()` to collect language items. Import maps and completion logic rely on namespace, visibility, and import provenance.

## Risks
Shadowing logic is intentionally subtle, especially for globs. The file notes unresolved cleanup work around glob visibility and macro shadowing. `name_of` and `names_of` are O(N), so new hot-path use can hurt performance. Import-chain traversal can only be correct if `use_imports_*` provenance is maintained consistently when entries are replaced. Legacy macro scope differs from normal macro namespace and can produce surprising lookup results if callers use the wrong accessor.

## Test/Build Signals
Scope behavior is indirectly covered by name-resolution tests, import/glob tests, macro expansion tests, and debug dumps. Coverage markers such as `import_shadowed` indicate expected cases around explicit import shadowing. A focused validation command for this area would be the `hir-def` crate tests, especially name resolution and macro expansion suites.
