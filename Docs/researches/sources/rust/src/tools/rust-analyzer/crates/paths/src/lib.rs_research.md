# Research: sources/rust/src/tools/rust-analyzer/crates/paths/src/lib.rs

## Purpose
Implements typed wrappers around `camino::Utf8Path`/`Utf8PathBuf` for absolute and relative path contracts.

## Important APIs/Data Structures
`AbsPathBuf`, `AbsPath`, `RelPathBuf`, `RelPath`, re-exported `camino` path/component types, conversion traits, `join`, `normalize`, `absolutize`, `strip_prefix`, and path accessors.

## Control Flow
Constructors validate absolute or relative status when owning buffers are created. Borrowed wrappers use transparent unsafe casts after invariant checks. Normalization iterates components, removing `.` and resolving `..` without filesystem canonicalization.

## Dependencies
Depends on `camino`, standard path/ffi/fmt/ops traits, and no filesystem IO for wrapper methods.

## Integration Points
Used wherever rust-analyzer wants UTF-8 paths plus type-level distinction between absolute and relative paths. Proc-macro-api serializes these wrappers through the `serde1` feature.

## Risks
Unsafe casts rely on transparent layout around `Utf8Path`. The crate intentionally panics or leaves APIs unimplemented for canonicalization/exists/display methods that would encourage IO or ambiguous behavior.

## Test/Build Signals
Validated by downstream compile checks and behavior in path-consuming crates; normalization and invariant panics are the main areas needing focused tests if changed.
