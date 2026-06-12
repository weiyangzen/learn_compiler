# Research: sources/rust/src/tools/remote-test-client/tests/lib.rs

## Purpose
This integration test file provides basic smoke coverage for the remote-test-client CLI.

## Important APIs/Data Structures
It uses `assert_cmd::cargo::cargo_bin_cmd!()` to run the built binary. Tests are `test_help` and `test_timeout`.

## Control Flow
`test_help` invokes `help`, decodes stdout, and checks it starts with `Usage:`. `test_timeout` sets a one-second connection timeout and an unreachable address, runs `spawn-emulator` with dummy paths, expects failure, and asserts stderr contains the timeout panic message.

## Dependencies
It depends on `assert_cmd` and the client binary from the package manifest.

## Integration Points
These tests validate the CLI behavior implemented in `src/main.rs` without requiring an emulator or server. They run under Cargo's integration test harness.

## Risks
The timeout test depends on the chosen address failing quickly enough and on panic formatting preserving the expected phrase. It does not validate the file-transfer or remote-execution protocol.

## Test/Build Signals
Passing tests show help dispatch works and `TEST_DEVICE_CONNECT_TIMEOUT_SECONDS` is honored when connection attempts fail.
