# Research: sources/rust/compiler/rustc_feature/src/tests.rs

## Purpose
This file contains unit coverage for parsing `RUSTC_BOOTSTRAP` into `UnstableFeatures`. It verifies the policy encoded in `UnstableFeatures::from_environment_value` without mutating the real process environment.

## Important APIs and Data Structures
The test imports `super::UnstableFeatures` and uses local closures `is_bootstrap` and `is_force_stable` to classify injected environment values. It checks for the `Cheat` and `Disallow` variants with `matches!`.

## Control Flow
`rustc_bootstrap_parsing` tests that `RUSTC_BOOTSTRAP=1` always enables cheat mode, crate-specific values only work when a matching crate name is provided, comma-delimited crate lists are accepted, unrelated crate names do not enable cheat mode, `0` is ignored, and `-1` forces stable behavior regardless of crate argument.

## Dependencies
The test depends only on the crate-local `UnstableFeatures` implementation and standard test infrastructure. It intentionally avoids `std::env::set_var` by calling the private injectable helper.

## Integration Points
The unit test anchors compiler bootstrap policy in the `rustc_feature` crate. It protects session setup and feature-gate behavior that depend on correct `RUSTC_BOOTSTRAP` interpretation.

## Risks
Coverage is focused on recognized values and crate-list matching. It does not test the `CFG_DISABLE_UNSTABLE_FEATURES` compile-time environment branch directly, so staged-build behavior still relies on broader bootstrap/testing coverage.

## Test/Build Signals
Running this crate's unit tests should execute `rustc_bootstrap_parsing`. Full compiler bootstrap and feature-gate UI tests provide additional signals that the environment policy is applied correctly.
