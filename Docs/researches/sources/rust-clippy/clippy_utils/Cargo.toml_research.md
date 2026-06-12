# Research: sources/rust-clippy/clippy_utils/Cargo.toml

## Purpose

This manifest defines the `clippy_utils` crate, a helper library for writing Clippy lints.

## Important APIs/Data Structures

The package is named `clippy_utils`, version `0.1.97`, edition `2024`, with repository, readme, license, keywords, and categories metadata. Dependencies include `arrayvec`, `itertools`, `rustc_apfloat`, and `serde` with derive support. The manifest also configures `unexpected_cfgs` checking and marks the crate as `rustc_private` for rust-analyzer.

## Control Flow

There is no executable control flow. Cargo uses the manifest to resolve dependencies, compile the library, and apply lint configuration.

## Dependencies

The direct dependencies support utility implementations: small fixed arrays, iterator helpers, floating-point parsing for const evaluation, and serialization. The rust-analyzer metadata signals use of rustc private crates in the source.

## Integration Points

Many Clippy lint crates depend on `clippy_utils`. Files in this work item use functionality configured by this manifest, such as `itertools`, `rustc_apfloat`, and rustc private APIs.

## Risks

Edition and dependency changes can affect a broad set of Clippy utilities. The `rustc_private` requirement ties builds to a rustc toolchain layout. The temporary `rustc_apfloat` dependency is noted as removable when f16/f128 parsing no longer needs it.

## Test/Build Signals

The main signal is building the `clippy_utils` crate under the rustc/Clippy toolchain. Dependency or lint config changes should be validated by Clippy's library tests and downstream lint builds.
