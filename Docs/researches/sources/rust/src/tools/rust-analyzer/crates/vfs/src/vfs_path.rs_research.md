# Research: sources/rust/src/tools/rust-analyzer/crates/vfs/src/vfs_path.rs

## Purpose
This file defines `VfsPath`, rust-analyzer's abstract path representation for real filesystem paths and virtual in-memory paths. It hides platform-specific path handling behind a stable VFS-facing API.

## Important APIs/Data Structures
`VfsPath` wraps private `VfsPathRepr`, either `PathBuf(AbsPathBuf)` or `VirtualPath(String)`. Public constructors and methods include `new_virtual_path`, `new_real_path`, `as_path`, `into_abs_path`, `join`, `pop`, `starts_with`, `strip_prefix`, `parent`, `name_and_extension`, and crate-private `encode`. `VirtualPath` implements virtual-only prefix, strip, pop, join, and basename/extension behavior. Conversions and formatting bridge `AbsPathBuf`, `AbsPath`, and display/debug output.

## Control Flow
Real paths delegate normalization, joins, popping, prefix checks, and strip-prefix behavior to `paths` types. Virtual paths operate on slash-separated strings: `join` resolves leading `../`, strips leading `./`, and appends; `pop` removes the last slash component; `name_and_extension` trims one trailing slash and splits the basename at the last dot. `encode` writes a representation tag and path bytes; on Windows it normalizes drive-letter casing and separators through a custom wide-byte encoder.

## Dependencies
The file depends on `paths::{AbsPath, AbsPathBuf, RelPath}` and platform-specific standard path encoding APIs. Windows builds include an internal `windows_paths` module for comparable encoding.

## Integration Points
`VfsPath` is the key type for path interning, file-set partitioning, anchored path resolution, and VFS iteration. Its `encode` method feeds the FST prefix map in `file_set.rs`, so ordering and equality semantics directly affect source-root classification.

## Risks
Virtual path operations are string-based and can create unusual paths if callers pass unexpected separators or absolute-like fragments. Real-path encoding is explicitly OS-dependent. Windows encoding has specialized tests but must stay aligned with `paths` normalization. `new_virtual_path` panics unless the input starts with `/`.

## Test/Build Signals
This file has virtual path extension tests in `vfs_path/tests.rs` and Windows-only encoding tests inside the module. Additional useful tests would cover `join`, `strip_prefix`, parent behavior, mixed real/virtual comparisons, and Unix real-path encoding.
