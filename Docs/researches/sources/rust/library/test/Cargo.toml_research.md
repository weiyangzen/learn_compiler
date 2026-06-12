# Research: sources/rust/library/test/Cargo.toml

## Purpose
Defines the unstable `test` crate, which backs rustc's generated test harness and benchmark support.

## Important APIs/data structures
The manifest uses `public-dependency`, declares package `test` on edition 2024, and depends publicly on path crates `std` and `core`. It also depends on `getopts` with `rustc-dep-of-std`; non-Windows-MSVC targets depend on `libc`.

## Control flow
Cargo resolves this manifest before compiling `src/lib.rs` and its modules. Conditional dependency resolution adds `libc` where process status handling needs Unix-like signal details.

## Dependencies
Internal dependencies are `../std` and `../core`; external crates are `getopts` and platform-conditional `libc`.

## Integration points
Integrated by rustc-generated `--test` binaries and the `sysroot` crate.

## Risks
Changing dependency visibility or versions can affect standard-library bootstrap. The platform condition must match code in `test_result.rs`.

## Test/build signals
Cargo build of `library/test` should compile `build.rs`, then the crate with cfg gates derived from compiler version.
