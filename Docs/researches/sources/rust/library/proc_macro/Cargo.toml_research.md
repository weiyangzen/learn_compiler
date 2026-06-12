# Research: sources/rust/library/proc_macro/Cargo.toml

## Purpose
Defines the standard-library `proc_macro` crate manifest used inside the Rust source tree.

## Important APIs/Data Structures
Declares package `proc_macro` version `0.0.0`, edition 2024, dependencies on sibling `std` and `core`, dependency on `rustc-literal-escaper` with `rustc-dep-of-std`, default feature `rustc-dep-of-std`, and an `unexpected_cfgs` lint allowing `cfg(bootstrap)`.

## Control Flow
Cargo/bootstrap uses this manifest to compile the proc_macro crate as part of the Rust standard library. The explicit `core` dependency works around rustdoc duplicate-lang-item issues when resolving doc links.

## Dependencies
Depends on in-tree `std` and `core` crates and the rustc dependency version of `rustc-literal-escaper`.

## Integration Points
Builds the crate whose bridge, diagnostic, escaping, token stream, span, literal, and proc macro registration APIs are represented by the other proc_macro files in this subset.

## Risks
Edition, feature, or dependency mismatches can break bootstrap rather than ordinary cargo workflows. The rustdoc workaround indicates documentation builds have special dependency-resolution constraints.

## Test/Build Signals
Signals come from Rust bootstrap/check/doc builds for `library/proc_macro`; manifest errors occur before crate compilation.
