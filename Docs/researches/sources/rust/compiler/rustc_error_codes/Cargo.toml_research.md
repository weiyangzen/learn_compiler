# Research: sources/rust/compiler/rustc_error_codes/Cargo.toml

## Purpose

This manifest defines the small `rustc_error_codes` crate, which centralizes the compiler's known error-code list.

## Important APIs/Data Structures

The package is `rustc_error_codes`, version `0.0.0`, edition `2024`. It has no declared dependencies.

## Control Flow

Cargo builds the crate as a dependency-free library. Its behavior is entirely in the Rust source macro that lists error codes.

## Dependencies

There are no normal dependencies in this manifest.

## Integration Points

The crate is consumed by `rustc_errors` and any tooling that needs the canonical list of error codes without depending on the rest of diagnostic infrastructure.

## Risks

Adding dependencies would increase the footprint of a crate intended to be simple and central. Edition or package-name changes would affect all diagnostic consumers.

## Test/Build Signals

Build success and downstream `rustc_errors` compilation are the main signals. Tidy checks also validate error-code documentation consistency.
