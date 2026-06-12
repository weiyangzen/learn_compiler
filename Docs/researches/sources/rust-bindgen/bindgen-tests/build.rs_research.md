# Research: sources/rust-bindgen/bindgen-tests/build.rs

## Purpose
Generates Rust test invocations for every C/C++ header in `tests/headers`, allowing the bindgen test crate to discover header-based test cases automatically.

## Important APIs/Data Structures
Uses `OUT_DIR`, `CARGO_MANIFEST_DIR`, `fs::read_dir`, `File::create`, and writes `test_header!(header_<name>, <path>);` entries into `tests.rs`.

## Control Flow
The script opens `OUT_DIR/tests.rs`, locates `tests/headers`, returns early if headers are missing, emits `cargo:rerun-if-changed=tests/headers`, filters `.h` and `.hpp` entries, sanitizes filenames into Rust identifiers, and writes macro invocations.

## Dependencies
Depends on Cargo build-script environment variables, the local `tests/headers` directory when available, and a test macro named `test_header!` in the consuming crate.

## Integration Points
Feeds generated tests into the bindgen test harness without hardcoding every header in source.

## Risks
The extension filter only covers `.h` and `.hpp` despite a TODO about other C++ header suffixes. Identifier sanitization can collide for similar filenames. Missing headers silently produce no generated cases after package pruning.

## Test/Build Signals
Cargo build output should include `rerun-if-changed`; `cargo test -p bindgen-tests` validates that generated `tests.rs` compiles and expands.
