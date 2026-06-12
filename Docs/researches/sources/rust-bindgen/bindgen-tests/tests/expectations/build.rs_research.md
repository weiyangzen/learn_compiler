# Research: sources/rust-bindgen/bindgen-tests/tests/expectations/build.rs

## Purpose
Generates modules for libclang-version-specific expectation files so Cargo runs their layout tests despite nested test directories.

## Important APIs/Data Structures
Uses constant `LIBCLANG_VERSION_DIRS`, `CARGO_MANIFEST_DIR`, `OUT_DIR`, `fs::read_dir`, canonical paths, and writes `libclang_version_specific_generated_tests.rs`.

## Control Flow
The build script marks itself and each libclang-version directory as rerun inputs, scans `.rs` files, turns paths into safe module identifiers, emits `#[path = "..."] mod ...;` declarations, and writes the generated module file into `OUT_DIR`.

## Dependencies
Depends on the `tests/libclang-9` directory, Cargo build-script variables, and Rust's `#[path]` module inclusion.

## Integration Points
Complements normal Cargo test discovery by pulling nested expectation files into the expectation crate.

## Risks
Only `libclang-9` is listed, so new version directories require updating this constant. Module names derived from full paths can be long and collision-prone in unusual path layouts.

## Test/Build Signals
`cargo test` in the expectation crate should compile the generated module file and rerun when version-specific expectation files change.
