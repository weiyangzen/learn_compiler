# Research: sources/rust/src/tools/build-manifest/build.rs

## Purpose
This build script queries `rustc` for target specifications and generates Rust source containing target and host lists for the build-manifest tool.

## Important APIs/Data Structures
`RustcTargets` stores `hosts` and `targets`. `collect_rustc_targets` runs `rustc --print=all-target-specs-json -Zunstable-options` with `RUSTC_BOOTSTRAP=1`, parses JSON metadata, and classifies tier 1/2 targets plus host-tool targets.

## Control Flow
The script reads the `RUSTC` environment variable, invokes rustc, asserts success, parses stdout as JSON, filters targets by metadata tier, and records all tier 1/2 targets while marking `host_tools == true` as hosts. `main` sanity-checks that the generated target lists look large enough and include `x86_64-unknown-linux-gnu`, then writes `HOSTS`, `TARGETS`, `MSI_INSTALLERS`, and `MINGW` static slices to `OUT_DIR/targets.rs`.

## Dependencies
It depends on standard process/filesystem/path formatting APIs plus build-dependencies `serde_json` and `serde`.

## Integration Points
The generated target information is consumed by the build-manifest crate at compile time via `include!` or equivalent generated-file usage outside this listed file.

## Risks
The script depends on unstable rustc output and metadata fields `tier` and `host_tools`. Missing metadata is skipped with stderr messages; rustc command failure panics. Build environments must provide `RUSTC`.

## Test/Build Signals
Successful Cargo build-script execution is the main signal. Assertions fail during tool compilation if rustc output shape or target coverage changes unexpectedly.
