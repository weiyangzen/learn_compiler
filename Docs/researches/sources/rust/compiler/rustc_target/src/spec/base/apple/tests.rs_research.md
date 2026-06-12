# Research: sources/rust/compiler/rustc_target/src/spec/base/apple/tests.rs

## Purpose
Contains unit tests for Apple base-target behavior.

## Important APIs/Data Structures
Tests use concrete Apple target constructors, `OSVersion`, and expected `Env`/`CfgAbi` values.

## Control Flow
`simulator_targets_set_env` builds all simulator targets and asserts both `target.env == Env::Sim` and backward-compatible `cfg_abi == CfgAbi::Sim`. `macos_link_environment_unmodified` checks macOS targets remove only non-macOS deployment variables. `test_parse_version` verifies one-, two-, and three-component OS version parsing.

## Dependencies
Depends on Apple target modules under `crate::spec::targets` and Apple helper types from the sibling module.

## Integration Points
Validates assumptions in `apple/mod.rs` that affect target cfgs, link environment cleanup, and deployment-version parsing.

## Risks
Coverage is focused rather than exhaustive; it does not verify every OS minimum or LLVM target spelling. Adding new simulator targets requires updating these tests.

## Test/Build Signals
Run the `rustc_target` unit test suite; failures here directly indicate Apple base option regressions.
