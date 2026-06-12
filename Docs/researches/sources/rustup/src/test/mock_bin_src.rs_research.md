# Research: sources/rustup/src/test/mock_bin_src.rs

## Purpose

This file is the Rust source compiled by `clitools::mock_bin` into a reusable mock executable. The same binary impersonates tools such as `rustc`, `cargo`, `rls`, and cargo subcommands by reading sidecar version files and responding to test-only command-line probes.

## Important APIs/Data Structures

- `main` dispatches on the first argument after the executable name.
- `--version` reads `<current_exe>.version` and `<current_exe>.version-hash` and prints `version (hash)`.
- Probe commands include `--empty-arg-test`, `--huge-output`, `--call-rustc`, `--recursive-cargo-subcommand`, `--recursive-cargo`, `--echo-args`, `--echo-path`, `--echo-cargo-env`, `--echo-current-exe`, and `--echo-rustup-toolchain-source`.
- `equivalent` is a Windows-only file identity helper using `GetFileInformationByHandle`; Unix returns false because the fallback case it supports is Windows-specific.

## Control Flow

At startup, `main` checks whether the executable stem starts with `cargo-`; if so it asserts the first argument matches the subcommand name, matching cargo subcommand invocation conventions. It then matches the next argument and either prints version/environment data, spawns `rustc` or `cargo`, emits large stderr output, or panics on unknown input.

The `--version` path has a Windows fallback for rustup's custom-toolchain cargo fallback. If sidecar files are not beside the running executable, it searches from the `fallback` directory back into `toolchains`, finds an equivalent hard-linked cargo binary, and reads that binary's sidecars.

## Dependencies

The file uses only the standard library plus a direct Windows FFI declaration for `GetFileInformationByHandle`. It depends operationally on sidecar files produced by `clitools::mock_bin` and on rustup setting environment variables such as `RUSTUP_TOOLCHAIN`, `RUSTUP_TOOLCHAIN_SOURCE`, `CARGO`, and `PATH`.

## Integration Points

Mock installer builders include this executable under `bin/<tool>`, and rustup proxy tests execute it through installed toolchains. It exercises cargo fallback, recursive proxy behavior, argument preservation, current executable reporting, and environment propagation from `Toolchain::set_env`.

## Risks

Every supported argument is test-specific; production-like behavior outside these probes intentionally panics. The Windows fallback path assumes the rustup fallback directory structure and hard-link identity behavior. `--huge-output` can stress process output capture. Recursive cargo probes depend on `PATH` ordering and recursion handling in rustup proxies.

## Test/Build Signals

The primary build signal is successful compilation by `rustc` inside `mock_bin`. Runtime signals include correct `--version` text in component tests, cargo fallback tests calling the intended rustc, recursive cargo tests terminating successfully, and stderr snapshots for echoed args/path/env.
