# Research: sources/rust/src/tools/remote-test-client/Cargo.toml

## Purpose
This manifest defines the `remote-test-client` Cargo package, a Rust 2021 binary used to communicate with `remote-test-server` for remote/emulated test execution.

## Important APIs/Data Structures
The package metadata sets `name = "remote-test-client"`, version `0.1.0`, and edition `2021`. The only declared dependency is `assert_cmd = "2"`, used by integration tests.

## Control Flow
Cargo uses this manifest to compile the client binary and its tests. No workspace or feature configuration is declared here.

## Dependencies
The manifest depends on Cargo's package resolver and the `assert_cmd` crate. Runtime dependencies are std-only in `src/main.rs`.

## Integration Points
Bootstrap/Cargo can build this tool as part of Rust's test infrastructure. The integration tests use Cargo's binary-discovery support through `assert_cmd`.

## Risks
Keeping `assert_cmd` in normal `[dependencies]` rather than `[dev-dependencies]` may broaden dependency closure for binary builds. No feature flags are available to tune platform-specific behavior.

## Test/Build Signals
Cargo build success compiles the client. `cargo test -p remote-test-client` exercises the help and connection-timeout tests from `tests/lib.rs`.
