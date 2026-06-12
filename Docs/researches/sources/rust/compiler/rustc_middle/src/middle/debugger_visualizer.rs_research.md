# Research: sources/rust/compiler/rustc_middle/src/middle/debugger_visualizer.rs

## Purpose
This file represents debugger visualizer files embedded in or associated with a crate, while allowing local file paths to be erased before metadata emission.

## Important APIs/Data Structures
`DebuggerVisualizerFile` contains visualizer source bytes in `Arc<[u8]>`, a `DebuggerVisualizerType`, and an optional `PathBuf`. `new` constructs a value with a path. `path_erased` clones the source arc and visualizer type while setting `path` to `None`.

## Control Flow
The only control flow is object construction and path erasure. `path_erased` avoids copying the underlying visualizer bytes by cloning the `Arc`.

## Dependencies
The module depends on `rustc_hir::attrs::DebuggerVisualizerType`, standard `Arc` and `PathBuf`, and rustc serialization/stable-hashing derives.

## Integration Points
The structure is used by attribute processing and metadata/codegen paths that need visualizer contents. The `path` field is retained for dep-info reporting but erased before crate metadata to avoid leaking local filesystem details.

## Risks
Failing to call `path_erased` before metadata emission can expose privacy-sensitive local paths. Sorting and hashing derives mean both source content and visualizer type affect deterministic metadata; path handling must be consistent across local and serialized forms.

## Test/Build Signals
Encoding/decoding derives validate metadata support. Tests should check debugger visualizer dep-info includes paths when appropriate, metadata excludes paths, and both supported visualizer types round-trip source bytes.
