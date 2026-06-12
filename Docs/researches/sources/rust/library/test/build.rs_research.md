# Research: sources/rust/library/test/build.rs

## Purpose
Emits Cargo build-script metadata for the `test` crate, especially the `enable_unstable_features` cfg used by CLI parsing.

## Important APIs/data structures
The script prints `cargo:rerun-if-changed=build.rs`, registers `cfg(enable_unstable_features)` for check-cfg, probes `$RUSTC -vV`, and emits `cargo:rustc-cfg=enable_unstable_features` when the compiler version contains `nightly` or `dev`.

## Control flow
Cargo runs `main`; `RUSTC` is read with fallback to `rustc`; version output is parsed as UTF-8; cfg is conditionally printed.

## Dependencies
Depends on `std::env`, `std::process::Command`, and rustc version text conventions.

## Integration points
The cfg feeds `cli.rs::is_nightly`, which gates `-Z unstable-options` features like JSON, JUnit, shuffle, fail-fast, and timing options.

## Risks
String matching on version output is simple and can misclassify unusual compilers. The `unwrap` calls make build failure immediate if rustc cannot run.

## Test/build signals
Build logs should show check-cfg registration, and nightly/dev builds should compile with `enable_unstable_features`.
