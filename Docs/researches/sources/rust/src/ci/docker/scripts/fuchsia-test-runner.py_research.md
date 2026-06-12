# Research: sources/rust/src/ci/docker/scripts/fuchsia-test-runner.py

## Purpose
This Python CLI manages the lifecycle for running Rust test binaries on a Fuchsia emulator: start environment, package tests, run tests, collect output, debug, stream syslog, stop, and clean up.

## Important APIs/Data Structures
`TestEnvironment` stores Rust build paths, SDK path, target triple, toolchain path, product bundle cache, and logging state. Important helpers are `check_call_with_logging`, `check_output_with_logging`, `atomic_link`, `build_id`, `generate_buildid_dir`, `ffx_cmd_env`, and CLI subcommands `start`, `run`, `stop`, `cleanup`, `debug`, and `syslog`.

## Control Flow
`start` creates an isolated temp area, starts an `ffx` daemon, downloads or reuses a product bundle, launches an emulator, creates and registers a package repository, and serializes environment state. `run` builds a Fuchsia component manifest around a Rust test binary, includes `libstd`, optional `libtest`, loader/runtime libraries, and passed shared libraries, publishes the package, runs `ffx test run`, then forwards captured stdout/stderr. `stop` prints logs, stops emulator and package server, stops `ffx`, and optionally deletes temp state.

## Dependencies
It depends on the Fuchsia SDK tools `ffx` and `cmc`, LLVM tools `llvm-readelf` and `llvm-objcopy`, Rust build artifacts, a compatible emulator product bundle, and Python stdlib concurrency, JSON, logging, and path utilities.

## Integration Points
Rust compiletest can invoke `run` for Fuchsia test binaries after `start`. The script integrates with Fuchsia SDK packaging, Rust target libraries under `build/.../rustlib/<target>/lib`, and debug tooling through `zxdb`.

## Risks
Risks include stale or dirty temp directories, Fuchsia SDK schema/output changes, emulator startup flakiness, hard-coded component manifest assumptions, missing build IDs, and mismatches between target triple and SDK architecture mapping.

## Test/Build Signals
Strong signals are a clean `start`, generated package manifests, successful `ffx package build` and `repository publish`, `run_summary.json` containing a passed case, and complete logs in the temp output tree.
