# Research: sources/rust-bindgen/bindgen-integration/Cargo.toml

## Purpose
Defines the `bindgen-integration` crate used to exercise bindgen behavior through a build script and Rust tests against generated C++ bindings.

## Important APIs/Data Structures
The manifest sets `build = "build.rs"`, marks the crate unpublished, and declares build dependencies on `bindgen` with experimental/default features and `cc`. Features forward `static`, `runtime`, and internal testing selectors to bindgen.

## Control Flow
Cargo runs `build.rs` before compiling the crate; generated Rust files are included by `src/lib.rs` tests through `OUT_DIR`.

## Dependencies
Depends on libclang through bindgen, a C/C++ compiler through `cc`, and Cargo build-script environment variables.

## Integration Points
This package is excluded from some clippy jobs but is part of the workspace and CI matrix test strategy for integration-level bindgen behavior.

## Risks
Build-script generated code must match test expectations on each libclang/platform combination; feature forwarding affects libclang loading/linking; compiler availability is required before tests can compile.

## Test/Build Signals
`cargo test -p bindgen-integration` validates the manifest by building C++ support code, generating bindings, and running the tests in `src/lib.rs`.
