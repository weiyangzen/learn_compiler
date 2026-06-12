# Research: sources/rust/compiler/rustc_serialize/Cargo.toml

## Purpose

This manifest defines the `rustc_serialize` compiler crate. The crate provides serialization infrastructure used inside rustc, including the source files outside this work item for opaque encoders, LEB128, and serialization traits.

## Important APIs and Data Structures

- Package metadata declares `name = "rustc_serialize"`, `version = "0.0.0"`, and `edition = "2024"`.
- Runtime dependencies are `indexmap`, `rustc_hashes`, `smallvec` with `union` and `may_dangle` features, and `thin-vec`.
- Dev dependencies are `rustc_macros` and `tempfile`.
- Tidy alphabetical comments bracket both dependency sections.

## Control Flow

Cargo uses this manifest to resolve and build the serialization crate and its test-only dependencies. The dependency set supports compact collections, deterministic/index-preserving maps, compiler hash helpers, and temporary files for tests.

## Dependencies

`indexmap` likely supports deterministic insertion-order maps in serialized data structures. `rustc_hashes` supplies compiler-specific hashing support. `smallvec` and `thin-vec` support compact serialized representations and allocation-sensitive paths. `rustc_macros` is test-only for compiler derive/proc-macro support, and `tempfile` supports filesystem-backed tests.

## Integration Points

The manifest integrates `rustc_serialize` into the rustc workspace. Other compiler crates can depend on it for serialization primitives. The dev dependencies enable local unit tests for serialization behavior without being required by normal compiler builds.

## Risks

Serialization crates are usually sensitive to dependency behavior, allocation patterns, determinism, and feature flags. Changing collection crates or `smallvec` features can affect ABI/layout assumptions, performance, or test coverage. The tidy alphabetical sections should remain ordered to satisfy repository checks.

## Test and Build Signals

Build signals are successful workspace compilation and tidy checks for the manifest. Test signals include `rustc_serialize` unit tests, especially LEB128, opaque encoder/decoder, hashing, and tempfile-backed tests that rely on the declared dev dependencies.
