# Research: sources/rust/src/tools/remote-test-server/Cargo.toml

## Purpose
This manifest defines the `remote-test-server` Cargo package, a Rust 2021 binary intended to run on an emulator or remote test device.

## Important APIs/Data Structures
The package metadata sets `name = "remote-test-server"`, version `0.1.0`, and edition `2021`. It declares no external dependencies.

## Control Flow
Cargo compiles the server from `src/main.rs` using only the Rust standard library.

## Dependencies
There are no crate dependencies. Runtime behavior depends on platform filesystem, TCP, process, and permission APIs.

## Integration Points
The binary is pushed or embedded by `remote-test-client` and is expected to listen on the protocol port used by the client.

## Risks
No feature flags or platform-specific dependency controls exist in the manifest, so all conditional behavior lives in source cfgs.

## Test/Build Signals
Cargo build success verifies std-only compilation for the selected target. No tests are declared in the manifest scope.
