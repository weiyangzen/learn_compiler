# Research: sources/rust/compiler/rustc_resolve/src/imports.rs

## Purpose

`imports.rs` defines the resolver's import model and the fixed-point algorithm that resolves `use`, glob, `extern crate`, `#[macro_use]`, and `#[macro_export]` imports. It owns the mutable state attached to each import, plants resolved import declarations into local modules, propagates glob imports to importers, finalizes import diagnostics, and records module children/reexports for metadata.

The file bridges raw import syntax and the module-resolution tables consumed by `ident.rs`. It also handles import-specific lints and errors: unresolved imports, private reexports, ambiguous glob reexports, hidden glob reexports, exported private dependencies, redundant imports, public use of private extern crates, and custom `#[diagnostic::on_unknown]` import messages.

## Important APIs/Data Structures

`PendingDecl<'ra>` tracks per-namespace single-import progress. `Pending` means resolution has not yet determined that namespace; `Ready(Some(decl))` means the namespace resolved to an import declaration; `Ready(None)` means it was determined not to resolve.

`ImportKind<'ra>` classifies import forms. `Single` stores source and target identifiers, per-namespace pending declarations, nested-use status, node id, and local def id. `Glob` stores maximum effective reexport visibility plus ids. `ExternCrate` stores source and target crate names. `MacroUse` and `MacroExport` represent macro-specific import-like declarations.

`OnUnknownData` stores a parsed `#[diagnostic::on_unknown]` directive when the feature is enabled. Its `from_attrs` helper uses `AttributeParser::parse_limited` to extract custom unresolved-import diagnostics from item attributes.

`ImportData<'ra>` is the arena-allocated import record. It stores kind, root and use-tree ids/spans, parent scope, module path prefix, cached imported module, visibility, visibility span, attribute metadata, and optional `OnUnknownData`. The type alias `Import<'ra>` is an interned pointer to `ImportData`, and identity is pointer-based rather than structural.

`NameResolution<'ra>` records all declarations for one name and namespace in a module. It stores pending single imports, the best non-glob declaration, the best glob declaration, and the original identifier span. `determined_decl` returns a stable result only when no unresolved single import can still change it; `best_decl` returns the current non-glob or glob declaration.

`Resolver::import_decl_vis` and `import_decl_vis_ext` compute the visibility of an import declaration from source declaration visibility and import visibility. They preserve the compatibility exception for public reexports of private `extern crate` declarations.

`Resolver::new_import_decl` wraps a source `Decl` in `DeclKind::Import`, computes visibility, updates glob max visibility, and records import span, expansion, ambiguity cells, and parent module.

`Resolver::try_plant_decl_into_local_module` inserts a declaration into a local module's `NameResolution`, with collision detection for non-globs and special selection logic for glob declarations.

`Resolver::resolve_imports` implements the fixed-point import resolver. `resolve_import` performs one import attempt and returns a count of still-indeterminate namespaces. `finalize_imports` performs final consistency checks and diagnostics after the fixed point stops.

`Resolver::resolve_glob_import` registers glob importers, copies determined declarations from the source module into the destination module, applies hygiene reverse glob adjustment, and records the partial resolution for the glob source module.

`Resolver::finalize_resolutions_in` converts final module resolution tables into `ModChild` and `AmbigModChild` metadata, including reexport chains.

## Control Flow

Import resolution starts with imports in `indeterminate_imports`. `resolve_imports` repeatedly drains that list, speculatively resolves each import, moves fully determined imports to `determined_imports`, and keeps the rest for another pass. The loop stops when the total indeterminate count stops decreasing.

For an import whose prefix module is not cached, `resolve_import` calls `maybe_resolve_path` on `import.module_path`. A failed or non-module prefix makes the import determined for this speculative pass; an indeterminate prefix leaves the import pending; a module prefix is cached in `import.imported_module`.

Single imports resolve separately in value, type, and macro namespaces. For each pending namespace, `maybe_resolve_ident_in_module` is called for the source identifier. Success creates a new import declaration and plants it under the target name. Determined failure removes the import from the target `NameResolution.single_imports`. Undetermined results keep that namespace pending and contribute to the fixed-point count.

Glob imports resolve by `resolve_glob_import`. The source must be a concrete module; attempting to glob import all crates emits an error. Local source modules remember the glob importer so future updates can be propagated. Existing determined children are copied into the importer as new import declarations, with visibility checks and ambiguity propagation.

Declaration planting goes through `try_plant_decl_into_local_module`, which updates the module's `NameResolution`. Non-glob declarations collide with existing non-globs and report the old declaration to the caller. Glob declarations use `select_glob_decl` to preserve or update ambiguity state, visibility ambiguity state, and re-fetched glob chains. `update_local_resolution` then propagates newly determined results through modules that glob-import this module.

Finalization starts by calling `finalize_resolutions_in` for all local modules and storing child metadata. Then each determined and remaining indeterminate import is passed to `finalize_import`. Unresolved errors are buffered and grouped by root use item before `throw_unresolved_import_error` emits E0432. Failed or indeterminate imports get dummy `Res::Err` import bindings where needed to avoid duplicate downstream diagnostics.

`finalize_import` re-resolves the import path with finalization enabled, checks consistency against speculative results, handles glob-specific self-import and visibility linting, enriches privacy errors with the outermost resolved item, finalizes all single-import namespaces, builds name suggestions, checks private reexports, records import results in `import_res_map`, and triggers path-starts-with-module lints for short paths.

Post-resolution linting in `lint_reexports` scans each final `NameResolution`. It reports source declarations that cannot be reexported at the import visibility, ambiguous public glob reexports, public glob reexports hidden by private names, and exported dependencies that come from private dependencies.

## Dependencies

The file depends on `rustc_ast` for AST items and node ids; `rustc_hir` and `rustc_hir::def` for attributes, `DefKind`, and partial resolutions; `rustc_middle` for metadata `ModChild`, `AmbigModChild`, `Reexport`, `TyCtxt`, and `Visibility`; `rustc_errors` for diagnostics, suggestions, and early lints; `rustc_session` for lint ids and feature gates; `rustc_span` for identifiers, spans, symbols, keywords, and edit-distance suggestions.

Resolver-local dependencies include `Resolver`, `CmResolver`, `Decl`, `DeclData`, `DeclKind`, `BindingKey`, `IdentKey`, `ImportSummary`, `LocalModule`, `ModuleOrUniformRoot`, `ParentScope`, `PathResult`, `PerNS`, `ScopeSet`, `Segment`, `Used`, `names_to_string`, and module-formatting helpers. It also calls diagnostic helpers from `crate::diagnostics` and error structs from `crate::errors`.

The file depends on `ident.rs` behavior through calls to `maybe_resolve_path`, `resolve_path`, `maybe_resolve_ident_in_module`, `resolve_ident_in_module`, and `resolve_ident_in_scope_set`. It provides the `Import` and `NameResolution` types consumed by those lookup routines.

## Integration Points

AST lowering or earlier resolver collection creates `ImportData` instances and initializes `NameResolution.single_imports` or module glob lists. This file assumes each import is unique on the resolver arena, so pointer identity is used for import set membership and comparison.

Module lookup integration is direct: successful import resolution plants `DeclKind::Import` declarations into local module tables, and `ident.rs` later treats those declarations the same as other module declarations while preserving import chains for visibility, diagnostics, and reexports.

Glob integration is bidirectional. Source modules store glob importers, and destination modules receive copies of source declarations. When a source module resolution becomes newly determined or changes visibility, `update_local_resolution` pushes the update into all glob importers.

Diagnostics integration is broad. The unresolved-import path uses custom on-unknown diagnostics when present, Levenshtein name suggestions, import-candidate suggestions, cfg-stripped checks, module parse-error suppression, and grouped multi-span E0432 emission. Privacy and reexport diagnostics coordinate with `privacy_errors`, `effective_visibilities`, and lint buffering.

Metadata integration occurs in `finalize_resolutions_in`, which produces `module_children` and `ambig_module_children` used by later compiler phases and metadata encoding. `ImportData::simplify` also converts import records into compact `Reexport` forms.

## Risks

The fixed-point algorithm relies on the indeterminate count decreasing. Incorrectly classifying a pending namespace as determined can lose valid imports; incorrectly keeping it pending can leave unresolved imports until finalization and produce noisy dummy bindings or diagnostics.

Import consistency is fragile because speculative and final resolution must agree. `finalize_import` contains delayed bugs and `span_bug!` checks for mismatches, with compatibility exceptions such as `issue_145575_hack_applied`. Changes in lookup order or ambiguity suppression can surface as internal consistency failures.

Glob imports are high risk. `select_glob_decl`, `remove_same_import`, visibility min/max ambiguity tracking, recursive ambiguity handling, and re-fetch behavior preserve historical behavior around ambiguous glob chains. Small simplifications can change exported APIs, warnings, or metadata reexport chains.

Visibility handling must balance correctness and compatibility. `import_decl_vis_ext` intentionally preserves a deprecation-lint exception for `pub use` of private `extern crate`, while ordinary private reexports become hard errors or lints. Incorrect visibility computation can either allow privacy leaks or reject accepted code.

Borrowing and propagation order are important. `update_local_resolution` intentionally drops the mutable borrow of a module resolution before propagating through glob importers, because glob cycles can reenter the same resolution table. Holding borrows across propagation risks runtime borrow failures or missed updates.

Dummy bindings suppress duplicate diagnostics but can mask logic bugs if inserted too early. The code only inserts dummies for failed or indeterminate imports after finalization and records them as used to avoid follow-on unused or unresolved noise.

Custom diagnostics and grouped unresolved errors can hide or reshape default diagnostics. Any changes to grouping by root id, span deduplication, parse-error suppression, or `on_unknown_attr` evaluation can affect many UI test baselines.

## Test/Build Signals

Useful test coverage should include simple single imports in all namespaces, renamed imports, nested imports, underscores, unresolved imports with suggestions, grouped unresolved imports in one use tree, custom `#[diagnostic::on_unknown]` messages, imports from modules with parse errors, and cfg-stripped module suggestions.

Glob tests should cover glob cycles, same-name glob ambiguity, different-visibility glob imports of the same item, glob reexports, hidden glob reexports, importing a module into itself, glob imports from traits under `import_trait_associated_functions`, and attempts to glob import all crates.

Visibility and lint tests should cover private reexports, crate-public reexports, public reexports of private extern crates, exported private dependencies, redundant imports, unused import visibility on globs, macro-rules reexport suggestions, and macro-use private warnings.

Integration tests should assert that speculative import resolution and final path resolution agree, that failed imports create only one useful diagnostic, that import results appear in `import_res_map`, and that module children/reexport metadata is correct for normal and ambiguous reexports.

Build signals are normal compiler crate builds plus resolver UI test suites. Because this file is diagnostic-heavy, expected stderr output, lint levels, feature-gate errors, and metadata/reexport behavior are primary validation signals.
