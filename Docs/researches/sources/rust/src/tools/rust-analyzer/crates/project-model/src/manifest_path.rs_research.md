# Research: sources/rust/src/tools/rust-analyzer/crates/project-model/src/manifest_path.rs

## Purpose
This file defines `ManifestPath`, a small wrapper around `AbsPathBuf` that guarantees the path has a parent directory, making manifest-based command working directories safe to access.

## Important APIs and Data Structures
- `ManifestPath { file: AbsPathBuf }` stores the absolute path.
- `TryFrom<AbsPathBuf>` rejects root paths with no parent.
- `From<ManifestPath> for AbsPathBuf` unwraps the underlying path.
- `parent()` returns the non-optional parent `AbsPath`.
- `is_rust_manifest()` identifies Cargo script manifests by `.rs` extension.
- `Display`, `Deref<Target = AbsPath>`, `AsRef` variants, and `Borrow<AbsPath>` make the wrapper usable where path types are expected.

## Control Flow
Construction is the main validation step: a path with no parent returns the original path as an error, otherwise it stores the path. After that, `parent()` can safely unwrap. Other methods delegate to the underlying `AbsPathBuf` or `AbsPath`.

## Dependencies
The file depends on `paths::{AbsPath, AbsPathBuf, Utf8Path}` and standard `fmt`, `ops`, and `Borrow`.

## Integration Points
`ManifestPath` is used throughout project-model for Cargo manifests, Cargo scripts, rust-project JSON manifests, sysroot manifests, and command current-directory selection. It protects call sites that frequently need `manifest.parent()`.

## Risks
The type guarantees only "has parent", not that the path exists or that it names a real manifest. The `canonicalize` method is declared as returning never and delegates to `AbsPath::canonicalize`, so callers should not treat it as a normal canonicalization helper.

## Test and Build Signals
There are no local tests. Correctness is indirectly validated by manifest discovery, metadata loading, and sysroot tests that construct and use `ManifestPath` values.
