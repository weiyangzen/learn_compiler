# Research: sources/rust/src/tools/rust-analyzer/crates/project-model/test_data/output/cargo_hello_world_project_model.txt

## Purpose

`cargo_hello_world_project_model.txt` is the baseline rendered crate graph expected from the `hello-world-metadata.json` Cargo fixture. It verifies how project-model lowers local Cargo targets and an external registry library into `CrateBuilder` entries.

## Important APIs and Data Structures

- The output contains five `CrateBuilder` entries.
- Crates 0-3 are local `hello-world` lib, bin, example, and integration-test targets, all edition 2018.
- Crate 4 is external `libc`, edition 2015, origin `Library`, version `0.2.98`.
- Local target dependencies include direct dependency on `libc`; non-lib local targets also depend on the local `hello_world` lib.
- Each crate renders `basic`, `extra`, `cfg_options`, `env`, and `ws_data`.

## Control Flow

The snapshot reflects `cargo_to_crate_graph`: add local package targets, attach local target-to-lib edges, add resolved package dependency edges to `libc`, inject Cargo environment variables, and compute active/potential feature cfgs. Non-workspace `libc` contributes only its library crate, not its test or build-script targets.

## Dependencies

This output depends on the Cargo metadata fixture, file-id assignment in the test harness, cfg injection defaults, cargo package env injection, and crate graph debug formatting. It also depends on the absence of loaded target data, rendered as `target_data_layout not loaded`.

## Integration Points

The file is a test oracle for Cargo workspace integration in `workspace.rs`. It checks package metadata parsing, target filtering, dependency graph construction, canonical display names, external crate origins, feature cfgs, and environment generation.

## Risks

Small changes in crate ordering, file-id assignment, env injection, or debug formatting can invalidate the snapshot. The dash-to-underscore distinction is important: canonical package names such as `hello-world` coexist with Rust crate names such as `hello_world`. Missing local-to-lib edges would break bin/example/test analysis.

## Test and Build Signals

A passing test should reproduce the five-crate graph. Local crates should include `rust_analyzer`, `test`, and `true`, version `0.1.0`, and `CARGO_*` values for `hello-world`. `libc` should include active cfgs `feature=default`, `feature=std`, and `true`, plus potential cfgs for all declared libc features.
