# Research: sources/rust/src/bootstrap/src/core/config/tests.rs

## Purpose
This file contains unit tests for bootstrap configuration parsing, CLI validation, override precedence, include handling, download-freshness decisions, and several compatibility parsers.

## Important APIs/Data Structures
- `parse` builds a test `Config` using `TestCtx` and a default `check` command.
- `get_toml` deserializes a TOML file through `TomlConfig`.
- `modified` constructs a `PathFreshness::HasLocalModifications` expectation.
- Tests use `TestCtx`, `git_test`, `Flags`, `TomlConfig`, `ChangeIdWrapper`, `Target`, `TargetSelection`, `BootstrapOverrideLld`, `CompilerBuiltins`, and `StringOrBool`.
- The test names document the covered behavior: `override_toml`, `override_toml_duplicate`, `rust_optimize`, `verify_file_integrity`, `rust_lld`, include-cycle tests, jobs precedence, CI flag behavior, and many path-freshness cases.

## Control Flow
Most tests build a synthetic bootstrap config through `TestCtx`, optionally adding TOML content and CLI arguments, then assert final `Config` fields. Include tests write temporary TOML files and ensure precedence, absolute/relative path handling, and cycle detection. Git freshness tests use `git_test` helpers to construct branch/upstream histories and compare `PathFreshness` outcomes.

## Dependencies
The tests depend on `build_helper::ci::CiEnv`, `build_helper::git::PathFreshness`, `clap`, `serde`, filesystem APIs, bootstrap config modules, clippy lint ordering helpers, LLVM invalidation path constants, and test utilities.

## Integration Points
This is the primary regression suite for the files in `core/config`. It also checks `download.rs` checksum verification through `Config::verify` and validates assumptions used by artifact download selection through the git freshness tests.

## Risks
The tests intentionally rely on synthetic contexts; they may not catch all platform-specific behavior. Some tests assert panic behavior, which protects current contracts but can make intentional error-message changes noisy. Git-history simulations encode subtle upstream detection heuristics and should be updated carefully when artifact-download freshness logic changes.

## Test/Build Signals
Running bootstrap unit tests should execute this file. Strong signals include clap debug assertion success, parser rejection of unknown fields, correct precedence order `--jobs` over `--set` over TOML, include cycle panics, checksum verification success, and expected path freshness for CI and local histories.
