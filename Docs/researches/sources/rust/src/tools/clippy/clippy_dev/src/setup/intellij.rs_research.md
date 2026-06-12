# Research: sources/rust/src/tools/clippy/clippy_dev/src/setup/intellij.rs

## Purpose
This file rewrites selected Clippy manifests to help IntelliJ resolve `rustc_*` internals from a local Rust compiler checkout.

## Important APIs/Data Structures
Public APIs are `setup_rustc_src(rustc_path)` and `remove_rustc_src`. `ClippyProjectInfo` records a display name, Cargo manifest, and library source for each supported project. Constants define the injected target-specific dependency section and normal dependencies section.

## Control Flow
Setup canonicalizes the provided Rust checkout path, appends `compiler`, validates it, and processes root, `clippy_lints`, and `clippy_utils`. For each project it reads the manifest and lib file, finds `extern crate rustc_*` lines, builds `path` dependencies under `[target.'cfg(NOT_A_PLATFORM)'.dependencies]`, and inserts that block before `[dependencies]`. Removal finds the injected section and deletes it.

## Dependencies
It uses `std::fs`, `File`, `Write`, `Path`, and `PathBuf`.

## Integration Points
This mutates Clippy manifests for IDE analysis and is coordinated by setup/remove commands. `utils::parse_cargo_package` can later detect the injected `NOT_A_PLATFORM` section as an IntelliJ hook signal.

## Risks
The injector uses simple line filtering and string replacement, so unusual manifest layouts or `extern crate` formatting can break it. Removal searches for section labels and can fail if formatting changes. It overwrites whole manifest files.

## Test/Build Signals
Validation should use fixture manifests/lib files with rustc extern crates, repeated setup calls, and removal. Build signals include ensuring modified manifests still parse as Cargo TOML.
