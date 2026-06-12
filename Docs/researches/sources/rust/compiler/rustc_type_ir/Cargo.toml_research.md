# Research: sources/rust/compiler/rustc_type_ir/Cargo.toml

## Purpose

`Cargo.toml` defines the `rustc_type_ir` crate package metadata, dependencies, and feature flags. This crate is the reusable type-IR layer shared by rustc and related solver code.

## Important APIs and Data Structures

- Package metadata sets `name = "rustc_type_ir"`, version `0.0.0`, and edition `2024`.
- Dependencies include `arrayvec`, `bitflags`, `derive-where`, `ena`, `indexmap`, `rustc-hash`, `rustc_abi`, `rustc_ast_ir`, `rustc_index`, `rustc_type_ir_macros`, `smallvec`, `thin-vec`, and `tracing`.
- Optional nightly-only dependencies include `rustc_data_structures`, `rustc_error_messages`, `rustc_macros`, `rustc_serialize`, and `rustc_span`.
- The default feature is `nightly`.

## Control Flow

Cargo uses the dependency and feature graph rather than runtime control flow. Enabling `nightly` activates rustc-internal crates, nightly features of sibling crates, and `smallvec` features `may_dangle` and `union`. Disabling default features leaves fallback paths in source files for non-nightly consumers.

## Dependencies

The manifest depends on local compiler crates by relative path and external crates for hashing, indexing, unification, small vectors, derive helpers, and tracing.

## Integration Points

This manifest is consumed by Cargo/bootstrap when building `rustc_type_ir`. Source modules use the `nightly` feature for serialization, stable hashing, small-size optimized containers, and stack-management integrations.

## Risks

Feature drift can break non-nightly builds if source files assume optional crates are always present. Dependency version or feature changes can alter derive behavior, hashing types, or data-structure aliases. The tidy alphabetical markers indicate ordering is checked by repository tooling.

## Test and Build Signals

Signals include successful builds with default nightly features and, where supported, without default features. Tidy should accept alphabetical dependency and feature ordering. Source cfg paths should compile under the selected feature set.
