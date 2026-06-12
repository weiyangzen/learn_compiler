# Research: sources/rust-clippy/tests/ui/useless_attribute.rs

## Purpose
Tests attributes that cannot affect the following item, especially lint-level attributes placed before imports, extern crates, macro uses, and reexports.

## Important APIs/Data Structures
Primary lint: `clippy::useless_attribute`. Uses `regex`, an auxiliary proc macro derive, modules with reexports, `#[allow]`, `#[cfg_attr]`, `#[rustfmt::skip]`, `#[expect]`, and namespace-qualified lint names.

## Control Flow
Top-level attributes and `test_indented_attr` produce diagnostics. Later modules cover import-specific exceptions, hidden glob reexports, ambiguous exports, unknown namespaces, and macro reexports.

## Dependencies
Depends on `regex`, `proc_macro_derive`, Rust lint namespaces, and Clippy/rustc lint interaction.

## Integration Points
Validates that Clippy understands attribute target applicability across imports, extern crates, modules, public reexports, and derived code.

## Risks
The file guards against both noisy false positives on meaningful import allows and missed warnings for dead attributes.

## Test/Build Signals
UI diagnostics are checked by `cargo uitest`; auxiliary proc macro expansion must not leak spurious findings.
