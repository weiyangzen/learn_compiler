# Research: sources/rust/src/bootstrap/bootstrap_test.py

## Purpose
This file contains Python unit tests for early bootstrap and configure behavior. It validates checksum verification, stamp freshness, configure argument parsing, TOML generation, and bootstrap Cargo command construction.

## Important APIs/Data Structures
`serialize_and_parse` runs `configure.parse_args`, serializes TOML with `write_config_toml`, and instantiates `bootstrap.RustBuild`. Test classes include `VerifyTestCase`, `ProgramOutOfDate`, `ParseArgsInConfigure`, `GenerateAndParseConfig`, and `BuildBootstrap`.

## Control Flow
Tests create temporary files/directories, patch `configure.err` for error-path assertions, parse configure arguments, generate config text, and inspect `RustBuild` outputs. `BuildBootstrap.build_args` optionally injects `BOOTSTRAP_TEST_CARGO_BIN`, `BOOTSTRAP_TEST_RUSTC_BIN`, `BUILD_DIR`, and `BUILD_PLATFORM` to make command generation work in different environments.

## Dependencies
The tests use `unittest`, `unittest.mock.patch`, `tempfile`, `hashlib`, `os`, `sys`, and the local `bootstrap` and `configure` modules. Python 3.11 `tomllib` is used opportunistically to validate generated TOML.

## Integration Points
The file can be run by `x test bootstrap` or directly with `python -m unittest src/bootstrap/bootstrap_test.py`. It covers the Python launcher and configure shim rather than the full Rust bootstrap crate.

## Risks
Tests that construct bootstrap build commands depend on an available Cargo unless environment overrides are provided. The direct import path manipulation assumes the test is run from a layout where `src/bootstrap` contains the modules. Some validations are skipped when `tomllib` is unavailable.

## Test/Build Signals
Passing tests indicate checksum verification, stamp invalidation, configure option handling, config serialization, warning flag propagation, and Cargo flag propagation remain stable. Failures often signal bootstrap CLI compatibility regressions.
