# Research: sources/rust-clippy/clippy_lints/src/cargo/feature_name.rs

## Purpose

`cargo/feature_name.rs` implements feature-name checks for `NEGATIVE_FEATURE_NAMES` and `REDUNDANT_FEATURE_NAMES`.

## Important APIs/Data Structures

The entry point is `check(cx, metadata)`. It uses sorted static `PREFIXES` and `SUFFIXES`, helper `is_negative_prefix`, and helper `lint`. A unit test `test_prefixes_sorted` protects the binary-search assumptions.

## Control Flow

`check` sorts each package's feature names, then uses `partition_point` to find matching negative or redundant prefixes and reverse-byte suffix matches. Negative prefixes such as `no-` and `not_` emit `NEGATIVE_FEATURE_NAMES`; prefixes such as `use-` and suffixes such as `_support` emit `REDUNDANT_FEATURE_NAMES`. The diagnostic suggests a renamed feature with the redundant substring removed.

## Dependencies

Dependencies include `cargo_metadata::Metadata`, Clippy diagnostics, rustc `LateContext`, `DUMMY_SP`, and parent cargo lint constants.

## Integration Points

This module is called from `Cargo::check_crate` using no-dependency Cargo metadata. It inspects manifest feature names rather than compiled Rust code.

## Risks

Risks include naming convention subjectivity and reliance on sorted prefix/suffix arrays. The suffix search sorts by reversed bytes, so the unit test is important for maintaining lookup correctness.

## Test/Build Signals

Build signals include the unit test passing and successful cargo metadata parsing. UI or integration tests should cover negative prefixes, redundant prefixes, redundant suffixes, packages with multiple features, and sorted-array regressions.
