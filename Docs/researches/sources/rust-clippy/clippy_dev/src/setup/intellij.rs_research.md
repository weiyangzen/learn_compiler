# Research: sources/rust-clippy/clippy_dev/src/setup/intellij.rs

## Purpose
This file modifies Clippy manifests so IntelliJ Rust can resolve rustc internal crates from a local rustc checkout, and can remove those injected dependencies later.

## Important APIs/data structures
Public APIs are `setup_rustc_src` and `remove_rustc_src`. `ClippyProjectInfo` records project name, Cargo manifest, and lib file. Constants identify the synthetic target dependency section and normal `[dependencies]` section.

## Control flow
Setup canonicalizes the rustc path, appends `compiler`, validates it, then processes the root, `clippy_lints`, and `clippy_utils` projects. For each project it reads the manifest and lib file, extracts `extern crate rustc_*` lines, and inserts path dependencies under `target.'cfg(NOT_A_PLATFORM)'.dependencies`. Removal finds that section and deletes it up to `[dependencies]`.

## Dependencies
It depends on source files containing explicit `extern crate rustc_*` declarations and manifests with a `[dependencies]` marker.

## Integration points
`main.rs` exposes setup/remove IntelliJ commands. `ClippyInfo` also detects whether this hook exists through manifest parsing.

## Risks
String replacement can fail if manifest layout changes. Setup skips files already containing the synthetic section.

## Test/build signals
Signals are modified manifests and improved IDE resolution. Build should remain unaffected because dependencies live under an impossible cfg.
