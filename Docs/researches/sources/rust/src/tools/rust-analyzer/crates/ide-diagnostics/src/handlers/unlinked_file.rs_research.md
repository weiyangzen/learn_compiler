# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/handlers/unlinked_file.rs

## Purpose
This handler warns when a file is not included in any discovered crate/module tree, which prevents full IDE services. It can suggest adding `mod`, `pub mod`, or `pub(crate) mod` declarations to an appropriate parent module.

## Important APIs/data structures
The entry point takes a `FileId` and appends to an accumulator `Vec<Diagnostic>`. It uses `SourceDatabase`, source roots and paths, `base_db::relevant_crates`, `hir::crate_def_map`, `ModuleSource`, `TextRange`, `TextEdit`, `SourceChange`, `Assist`, `Severity::WeakWarning`, and path components from `paths::Utf8Component`.

## Control flow
`unlinked_file` computes a full-file range, calls `fixes`, and changes the message/range depending on whether an actionable module insertion exists. `fixes` first tries to relate the file path to discovered crate roots and inline module chains, then falls back to walking parent paths such as `foo.rs` and `foo/mod.rs`. `make_fixes` inserts module declarations after existing outline modules, before the first item, or into an empty source/module body.

## Dependencies
This handler depends on source-root path mapping, crate discovery, crate definition maps, module origin/source lookup, and syntax item-list formatting. It also uses line index data to avoid over-highlighting when no fix is available.

## Integration points
It emits `DiagnosticCode::Ra("unlinked-file", Severity::WeakWarning)` and uses file-system-aware source changes anchored at the parent module file. The message is tuned for editor behavior around project-linking popups.

## Risks
Path/module inference is heuristic and must handle `mod.rs`, inline modules, existing cfg-disabled module declarations, empty files, and crate startup states. The code intentionally suppresses fixes when a matching outline `mod` already exists because it may be cfg-gated.

## Test/build signals
Tests cover inserting before first item, appending to existing module groups, empty files, inline module bodies, `mod.rs`, nested modules, already-existing modules, and no-fix cases.
