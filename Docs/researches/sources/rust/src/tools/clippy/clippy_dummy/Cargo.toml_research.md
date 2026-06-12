# Research: sources/rust/src/tools/clippy/clippy_dummy/Cargo.toml

## Purpose
This manifest describes the `clippy_dummy` crate, a crates.io-facing dummy package that tells users Clippy is no longer installed from crates.io.

## Important APIs/Data Structures
The package is named `clippy_dummy` with a comment noting it is renamed to `clippy` before publishing. It sets version `0.0.303`, edition `2024`, metadata such as readme, description, repository, license, keywords, and categories, and declares `build = 'build.rs'`.

## Control Flow
Cargo executes `build.rs` during build. The crate's normal binary source is not intended to compile successfully because the build script exits first.

## Dependencies
The only build dependency is `term = "0.7"`, used for colored terminal diagnostics in the build script.

## Integration Points
This manifest integrates with publishing workflows that reserve or update the legacy `clippy` package and redirect users to `rustup component add clippy`.

## Risks
Publishing requires the intended rename step; publishing as `clippy_dummy` would not serve the legacy package purpose. The build script deliberately fails builds, so this crate must not be treated like a normal workspace member for successful compilation.

## Test/Build Signals
The expected build signal is failure during build script execution with a helpful message. Metadata checks should verify the crate still carries the intended package information and build dependency.
