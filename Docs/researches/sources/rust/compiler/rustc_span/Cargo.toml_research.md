# Research: sources/rust/compiler/rustc_span/Cargo.toml

## Purpose
This manifest defines the `rustc_span` compiler crate package metadata and dependencies. The crate provides span, source map, hygiene, hashing, and source-file support used throughout the compiler.

## Important APIs/Data Structures
The manifest declares package name `rustc_span`, version `0.0.0`, and edition `2024`. Dependencies include external crates for bitflags, BLAKE3, derive helpers, index maps, integer formatting, MD5/SHA1/SHA2 hashing, scoped TLS, tracing, and Unicode width. It also depends on local compiler crates such as `rustc_arena`, `rustc_data_structures`, `rustc_hashes`, `rustc_index`, `rustc_macros`, and `rustc_serialize`.

## Control Flow
There is no runtime control flow. Cargo uses this file to resolve and build the crate dependency graph. The dependency list is kept in tidy-alphabetical order between comments.

## Dependencies
The listed dependencies support span storage, stable hashing, source-file checksum algorithms, serialization, arena allocation, macros, tracing, and Unicode display-width calculations.

## Integration Points
Compiler crates depending on `rustc_span` inherit this dependency surface. Source-file analysis and source-map code rely on the hash crates and Unicode width support declared here.

## Risks
Changing dependency versions can affect compiler reproducibility and lockfile resolution. Removing local compiler dependencies can break span/source-map modules at compile time. The tidy comments imply repository tooling may enforce alphabetical order.

## Test/Build Signals
The primary signals are Cargo/check build success for `rustc_span` and tidy checks for dependency ordering. There are no tests in the manifest itself.
