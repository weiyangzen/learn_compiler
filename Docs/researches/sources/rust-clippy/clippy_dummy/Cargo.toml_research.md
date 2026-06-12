# Research: sources/rust-clippy/clippy_dummy/Cargo.toml

## Purpose
This manifest defines the deprecated `clippy_dummy` crate, a crates.io placeholder that tells users to install Clippy through rustup instead of using the old published crate.

## Important APIs/data structures
The package metadata names `clippy_dummy`, sets version `0.0.303`, edition `2024`, readme, description, repository, license, keywords, categories, and `build = 'build.rs'`. Its only build dependency is `term = "0.7"`.

## Control flow
Cargo runs `build.rs` before compiling the dummy binary. The build script always exits with failure, so the crate should not proceed to normal compilation.

## Dependencies
It depends on the `term` crate for colored terminal output in the build script.

## Integration points
The manifest is packaging-facing rather than lint-engine-facing. It integrates with Cargo's build-script mechanism.

## Risks
The crate intentionally fails builds; changing metadata or the build script could accidentally make the dummy installable.

## Test/build signals
A correct build signal is failure during the build script with a message directing users to `rustup component add clippy`.
