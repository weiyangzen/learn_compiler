# Research: sources/rust/src/tools/miropt-test-tools/Cargo.toml

## Purpose
This manifest defines the `miropt-test-tools` helper crate used by MIR optimization tests.

## Important APIs/data structures
Important manifest fields are package metadata, edition/workspace inheritance, library target defaults, and dependency declarations. Notable declarative keys/sections include `[package]`, `name`, `version`, `edition`, `[dependencies]`.

## Control flow
Control flow is declarative: the owning tool reads the configuration and applies the fields during test selection, target loading, or crate compilation.

## Dependencies
Dependencies are declared by TOML metadata rather than Rust `use` items; consumers are Cargo and the surrounding build/test infrastructure.

## Integration points
Integration point is the MIR optimization test infrastructure that discovers expected files and pass outputs.

## Risks
Key risks: schema drift or typo-level edits can break automation before runtime tests begin.

## Test/build signals
Build signal is manifest/config parsing by the owning tool; TOML syntax and referenced package metadata must remain valid.
