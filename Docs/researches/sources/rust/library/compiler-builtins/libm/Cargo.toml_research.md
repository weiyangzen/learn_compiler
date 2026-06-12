# Research: sources/rust/library/compiler-builtins/libm/Cargo.toml

## Purpose

Declares the standalone `libm` crate package metadata, feature flags, development dependency, MSRV, edition, and lint configuration within compiler-builtins.

## Important APIs/Data Structures

Package metadata names the crate `libm` version `0.2.16`, describes it as pure Rust `libm`, classifies it as `no-std`, and sets MIT licensing. Features include default `arch`, `unstable`, `unstable-intrinsics`, `unstable-public-internals`, `unstable-float`, and deprecated no-op `force-soft-floats`. `no-panic` is a dev-dependency. The lints section whitelists compiler-builtins-specific cfg feature values.

## Control Flow

Cargo reads this manifest before build scripts. Enabled features become `CARGO_FEATURE_*` environment variables consumed by `configure.rs`. Default builds enable architecture-specific code through `arch`; `unstable` activates intrinsic and float feature families; `unstable-public-internals` exposes internals for testing.

## Dependencies

The manifest feeds `build.rs` and `configure.rs` via Cargo environment variables. It also controls cfg paths in `src/lib.rs`, `src/libm_helper.rs`, and math modules through generated cfgs such as `intrinsics_enabled`, `f16_enabled`, and `f128_enabled`.

## Integration Points

This is the crate-level integration point with Cargo, docs, packaging, and compiler-builtins feature composition. The `unexpected_cfgs` lint configuration lets this crate compile both standalone and embedded in compiler-builtins feature environments.

## Risks

Feature names are externally visible API, so changes can break downstream users. The deprecated `force-soft-floats` feature is intentionally inert but retained for compatibility. MSRV and edition settings constrain syntax and dependency choices.

## Test/Build Signals

Build signals include Cargo feature resolution, unexpected cfg warnings, and build script cfg output. Package metadata affects publishing and dependency consumers rather than runtime tests.
