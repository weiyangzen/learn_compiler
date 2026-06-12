# Research: sources/rust/compiler/rustc_resolve/src/check_unused.rs

## Purpose

`check_unused.rs` emits resolver-owned lints for unused imports, unused extern crates, deprecated `#[macro_use] extern crate`, and unnecessary qualifications. It lives in `rustc_resolve` because it needs resolver import-use state and finalizes privacy/use information for `use` items before later compiler phases handle trait-import candidates.

## Important APIs and Data Structures

- `UnusedImport` stores a cloned root `UseTree`, root node ID, item span, and unused child IDs.
- `UnusedImportCheckVisitor` walks AST `use` trees and extern crate items while consulting resolver state.
- `ExternCrateToLint` records spans and rename/attribute details for extern crate diagnostics.
- `UnusedSpanResult` describes fully used, fully unused, and partially unused tree spans.
- `calc_unused_spans()` computes diagnostic spans and rustfix removal spans.
- `Resolver::check_unused()` is the entry point that emits lints and filters conflicting lint suggestions.

## Control Flow

`check_unused()` first scans `potentially_unused_imports` to collect unused extern-crate candidates and emit immediate macro-use lint cases. It then walks the AST with `UnusedImportCheckVisitor`, which groups unused nested imports by their root `use` item and records extern crate items. After extern crate reporting, it calls `calc_unused_spans()` for each unused import group, builds diagnostics and rustfix suggestions, and optionally adds test-module hints.

The pass then collects redundant import candidates from local module resolutions, records redundant single imports, and finally emits `UNUSED_QUALIFICATIONS` only when the suggested qualification removal will not conflict with unused or redundant import fixes.

## Dependencies

The file depends on AST visitor infrastructure, resolver import state, `Import` and `ImportKind`, `DeclKind`, `LateDecl`, effective visibility data, lint definitions from `rustc_session`, diagnostic helpers in `crate::errors`, spans/source snippets, and resolver module lookup helpers.

## Integration Points

`build_reduced_graph.rs` creates `potentially_unused_imports`, `import_use_map`, macro-use import records, extern-crate maps, and module declarations consumed here. Method resolution later handles `maybe_unused_trait_imports` that cannot be finalized in this pass. The lint buffer stores diagnostics for later emission under lint levels.

## Risks

Rustfix spans for nested imports must avoid overlap and preserve valid syntax, especially when removing braces around a single remaining child or preserving `self`. Public imports and dummy-span generated imports are intentionally excluded. Trait imports may appear unused until method resolution. Extern crate suggestions must account for editions, attributes, renames, extern prelude entries, and `no_implicit_prelude`. Qualification suggestions can conflict with unused-import removals, so filtering is necessary.

## Test and Build Signals

Signals include UI and rustfix tests for unused nested imports, empty groups, underscore imports, public imports, trait imports, extern crate removal/replacement, macro-use lints, test-module hints, redundant imports, and unused qualification diagnostics without conflicting suggestions.
