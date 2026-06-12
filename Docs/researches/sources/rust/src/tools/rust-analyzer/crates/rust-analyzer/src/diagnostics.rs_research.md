# Research: sources/rust/src/tools/rust-analyzer/crates/rust-analyzer/src/diagnostics.rs

## Purpose

This file manages rust-analyzer diagnostics that need to stay synchronized with an LSP client. It stores native syntax diagnostics, native semantic diagnostics, flycheck diagnostics, quick fixes attached to flycheck diagnostics, and the set of files whose published diagnostics changed.

It also provides helper functions for computing native diagnostics from an analysis snapshot and converting `ide::Diagnostic` values into LSP diagnostics.

## Important APIs/Data Structures

- `DiagnosticsMapConfig`: configuration for external diagnostic processing, including remap prefixes, warnings-as-info, warnings-as-hint, and check diagnostics to ignore.
- `DiagnosticCollection`: central mutable store for diagnostics. It tracks `native_syntax`, `native_semantic`, `check`, shared `check_fixes`, changed files, and a generation counter.
- `WorkspaceFlycheckDiagnostic`: per-flycheck workspace container keyed by optional `PackageSpecifier`.
- `PackageFlycheckDiagnostic`: generation-tagged diagnostics grouped by `FileId`.
- `CheckFixes`: shared `Arc<Vec<FxHashMap<Option<PackageSpecifier>, FxHashMap<FileId, Vec<Fix>>>>>`.
- `Fix`: stores one `lsp_ext::CodeAction` and the LSP ranges from which the fix can be triggered.
- `NativeDiagnosticsFetchKind`: selects syntax versus semantic diagnostics for `fetch_native_diagnostics`.
- `DiagnosticsGeneration`: `usize` generation token used to discard stale flycheck/native results and clear old entries.

## Control Flow

Flycheck diagnostics are added with `add_check_diagnostic`. The collection grows its `check` vector to the requested flycheck ID, creates or updates the package bucket, ignores diagnostics from an older generation, deduplicates by source/severity/range/message, records any quick fix in `check_fixes`, appends the diagnostic, and marks the file as changed.

Flycheck cleanup has multiple levels. `clear_check` removes all packages for one flycheck ID. `clear_check_all` removes all flycheck diagnostics and fixes. `clear_check_for_package` removes one package. `clear_check_older_than` and `clear_check_older_than_for_package` drop stale package buckets based on generation and remove matching fixes. All cleanup paths mark affected file IDs as changed so the client can be republished with empty or reduced diagnostics.

Native diagnostics are set with `set_native_diagnostics`, which accepts either syntax or semantic task results. Diagnostics are sorted by range. If a file already has identical diagnostics, no change is reported. Newer generations replace existing diagnostics; same-or-older generations are merged and resorted to support concurrent worker output, including macro-related diagnostics.

`diagnostics_for` returns a chained iterator over syntax, semantic, and flycheck diagnostics for a file. `take_changes` drains and returns changed file IDs. `next_generation` advances and returns the collection generation counter.

`fetch_native_diagnostics` computes diagnostics for a slice of subscribed files from a `GlobalStateSnapshot`. It obtains line indexes and source-root-specific config, runs syntax or semantic analysis, converts diagnostics for the current file immediately, and temporarily stores diagnostics that point at other files. It later groups those cross-file diagnostics by file ID and adds them back only if the target file is subscribed.

`convert_diagnostic` maps an `ide::Diagnostic` into `lsp_types::Diagnostic`, including range conversion, severity, code, code-description URL, source, message, unnecessary tags for unused diagnostics, and empty related/data fields.

## Dependencies

The file depends on:

- `ide::FileId` and `ide::Diagnostic` production APIs through `GlobalStateSnapshot.analysis`.
- `ide_db::FxHashMap` and `DbPanicContext`.
- `crate::global_state::GlobalStateSnapshot` for analysis, config, and line-index access.
- `crate::main_loop::DiagnosticsTaskKind` for native diagnostic task results.
- `crate::flycheck::PackageSpecifier` for package-scoped check diagnostics.
- `crate::lsp` and `crate::lsp_ext` for LSP conversion and code actions.
- `lsp_types` diagnostic structures.
- `rustc_hash::FxHashSet`, `smallvec::SmallVec`, `triomphe::Arc`, `itertools::Itertools`, and `stdx::iter_eq_by`.

## Integration Points

`DiagnosticCollection` is designed for the main loop or global state to aggregate diagnostic work from native analysis tasks and flycheck output, then publish only files returned by `take_changes`.

`fetch_native_diagnostics` integrates with background diagnostics workers. It respects the active `Config::diagnostics(Some(source_root))` result and skips semantic diagnostics when disabled. `convert_diagnostic` is the bridge from rust-analyzer's internal diagnostic representation to LSP payloads.

`CheckFixes` links flycheck diagnostics to LSP code actions. Because it is behind `Arc`, the collection can share fixes with snapshots while still using `Arc::make_mut` when modifying current state.

## Risks

- Diagnostic equality ignores fields such as code, code description, tags, related information, and data. This is sufficient for current dedup/update logic only if source, severity, range, and message uniquely identify behavior that matters to publication.
- Same-or-older native generations are merged rather than replaced, which handles concurrent worker output but can retain stale diagnostics if generation accounting is wrong.
- Flycheck package keys use `Option<PackageSpecifier>`, so package-specific and package-unknown diagnostics share the same maps but must be cleared with the exact key shape.
- `fetch_native_diagnostics` uses `break` when a line index cannot be loaded for a grouped cross-file diagnostic target; that stops processing remaining grouped odd diagnostics.
- `subscriptions.contains(&file_id)` is a linear membership check over the subscribed file slice backing array; this is simple but may matter for large subscription sets.
- `Arc::make_mut` on `check_fixes` can clone shared fix data when snapshots exist, so large fix sets may have update costs.

## Test/Build Signals

This file has no local unit tests. Its signals are primarily integration tests and runtime behavior around diagnostics publication, flycheck parsing, code actions, and native analysis tasks.

Useful focused validation includes checking that duplicate flycheck diagnostics are suppressed, stale generations are cleared, native syntax and semantic results merge or replace as intended, changed file IDs are drained exactly once by `take_changes`, and cross-file native diagnostics from macros are published only for subscribed files.
