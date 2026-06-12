# Research: sources/rust/src/tools/rust-analyzer/crates/hir-def/src/nameres/mod_resolution.rs

## Purpose

`nameres/mod_resolution.rs` resolves Rust `mod foo;` declarations to source files and tracks the logical directory context for nested modules. It implements rust-analyzer's module-file candidate logic for `foo.rs`, `foo/mod.rs`, and `#[path = "..."]` declarations.

## Important APIs and Data Structures

- `ModDir` stores the logical `DirPath`, whether the root owner is a non-directory file, and current module nesting depth.
- `ModDir::root` creates the initial module directory.
- `ModDir::descend_into_definition` computes the child directory for inline modules.
- `ModDir::resolve_declaration` returns the resolved `EditionedFileId`, whether the target is `mod.rs`, and the next `ModDir`, or returns candidate paths for diagnostics.
- `DirPath` wraps a directory string with the invariant that it is empty or ends in `/`.

## Control Flow

For inline modules, `descend_into_definition` appends the module name or joins a `#[path]` attribute and creates a child directory. For out-of-line declarations, `resolve_declaration` builds candidate files from `#[path]` or from `name.rs` and `name/mod.rs`, resolves each against the original file respecting includes, and returns the first file found. It also chooses the next directory context based on whether the resolved file is a directory owner (`mod.rs` or `#[path]`) or a non-directory owner like `foo.rs`.

## Dependencies

The file depends on `arrayvec::ArrayVec`, `base_db::AnchoredPath`, `hir_expand::EditionedFileId`, `Name`, `HirFileId`, and `DefDatabase::resolve_path`. It is called by `collector.rs` while collecting out-of-line and inline modules.

## Integration Points

Resolved module files become `ModuleOrigin::File` entries in `DefMap`. Candidate path lists are fed into unresolved-module diagnostics. Include-aware original-file handling ensures modules declared from included or macro-derived contexts anchor resolution consistently with rust-analyzer's file model.

## Risks

The `MOD_DEPTH_LIMIT` prevents circular or runaway module nesting but can reject pathological valid-looking trees. `#[path]` joining normalizes backslashes and strips leading `./`, but the file comments note this is not a perfect platform-agnostic representation. Incorrect `root_non_dir_owner` behavior would make nested modules search the wrong directory after `foo.rs` versus `foo/mod.rs`.

## Test and Build Signals

Signals include module resolution tests for sibling `foo.rs`, directory `foo/mod.rs`, inline nested modules, `#[path]` attributes, missing-module diagnostics with correct candidates, include-macro anchoring, and circular module-depth protection.
