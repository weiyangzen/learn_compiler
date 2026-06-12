# Research: sources/rust/compiler/rustc_codegen_gcc/build_system/Cargo.toml

## Purpose
This manifest defines the `y` build-system command binary for `rustc_codegen_gcc`.

## Important APIs/Data Structures
It declares package `y`, edition 2024, a dependency on `boml 0.3.1`, and a binary target named `y` at `src/main.rs`.

## Control Flow
Cargo reads this manifest when `y.sh` runs `cargo run --manifest-path build_system/Cargo.toml -- ...`.

## Dependencies
It depends only on `boml`, with the rest of the build-system functionality implemented in local modules.

## Integration Points
This is the manifest for all repository automation commands exposed through `./y.sh`.

## Risks
Changing the bin name or path breaks `y.sh`. Adding dependencies affects command startup time and CI caching.

## Test/Build Signals
`cargo test` in `build_system` and any successful `./y.sh` command validate this manifest.
