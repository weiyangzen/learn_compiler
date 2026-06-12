# Research: sources/rust/src/tools/build-manifest/Cargo.toml

## Purpose
This manifest defines the `build-manifest` tool used in Rust distribution manifest generation.

## Important APIs/Data Structures
The package is named `build-manifest`, version `0.1.0`, edition `2021`. Runtime dependencies include `toml`, `serde`, `serde_json`, `anyhow`, compression/archive crates `flate2`, `xz2`, `tar`, hashing crates `sha2` and `hex`, and `rayon` for parallel work. Build dependencies include `serde` and `serde_json`.

## Control Flow
No runtime control flow is present in the manifest. Cargo uses dependencies and build-dependencies to compile the tool and its build script.

## Dependencies
The manifest provides the dependency basis for manifest parsing/writing, archive handling, checksums, and build-time target discovery.

## Integration Points
`build.rs` uses build-dependencies to generate target metadata at compile time, while `src/checksum.rs` uses runtime dependencies such as `sha2` and `rayon`.

## Risks
Dependency version changes can affect distribution manifest reproducibility, compression behavior, or checksum generation performance. Build dependencies must stay sufficient for target metadata generation.

## Test/Build Signals
Cargo build of the tool and successful build-script execution are the immediate signals from this file.
