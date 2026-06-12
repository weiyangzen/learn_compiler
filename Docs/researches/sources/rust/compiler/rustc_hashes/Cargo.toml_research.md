# Research: sources/rust/compiler/rustc_hashes/Cargo.toml

## Purpose
This manifest defines the `rustc_hashes` crate, which wraps stable hash outputs in fixed-size hash types for more predictable encoding and hashing behavior.

## Important APIs and Data Structures
The manifest sets `name = "rustc_hashes"`, version `0.0.0`, edition `2024`, and depends on `rustc-stable-hash = "0.1.0"`.

## Control Flow
There is no runtime control flow in the manifest. Cargo uses it to provide the `rustc_stable_hash` traits and hash type consumed by `src/lib.rs`.

## Dependencies
`rustc-stable-hash` provides `FromStableHash` and `SipHasher128Hash`, which are required to construct `Hash64` and `Hash128` from stable hasher output.

## Integration Points
Compiler crates use this package through the workspace when they need fixed-size encodable hash wrappers rather than raw integer hashes.

## Risks
Changing the `rustc-stable-hash` version or dependency name can break conversion traits and stable hash compatibility. Adding dependencies would increase the crate's bootstrap footprint.

## Test/Build Signals
Successful compilation of `rustc_hashes` and dependent crates is the main signal. Encoding and stable hashing behavior should be validated in downstream serialization tests.
