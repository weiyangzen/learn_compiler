# Research: sources/rust/src/tools/opt-dist/Cargo.toml

## Purpose
This manifest defines the `opt-dist` crate used for optimized Rust distribution builds.

## Important APIs/data structures
Important manifest fields include package metadata, binary/library dependencies, workspace inheritance, and crates such as `anyhow`, `camino`, and builder support. Notable declarative keys/sections include `[package]`, `name`, `version`, `edition`, `[dependencies]`, `build_helper`, `env_logger`, `log`.

## Control flow
Control flow is declarative: the owning tool reads the configuration and applies the fields during test selection, target loading, or crate compilation.

## Dependencies
Dependencies are declared by TOML metadata rather than Rust `use` items; consumers are Cargo and the surrounding build/test infrastructure.

## Integration points
Integration point is the optimized distribution build pipeline, especially bootstrap, PGO, BOLT, metrics, and artifact handling.

## Risks
Key risks: schema drift or typo-level edits can break automation before runtime tests begin; command construction and filesystem paths affect real build artifacts, so quoting, working directories, and backups are critical.

## Test/build signals
Build signal is manifest/config parsing by the owning tool; TOML syntax and referenced package metadata must remain valid.
