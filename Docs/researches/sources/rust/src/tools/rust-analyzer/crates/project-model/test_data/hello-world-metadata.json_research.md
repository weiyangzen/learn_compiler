# Research: sources/rust/src/tools/rust-analyzer/crates/project-model/test_data/hello-world-metadata.json

## Purpose

`hello-world-metadata.json` is a captured Cargo metadata fixture for a small Cargo workspace. It models a local `hello-world` package that depends on registry `libc`, and it provides the raw package, target, dependency, feature, and workspace fields used to build the expected Cargo crate graph.

## Important APIs and Data Structures

- `packages` contains local package `hello-world 0.1.0` and registry package `libc 0.2.98`.
- `hello-world` has lib, bin, example, and integration-test targets, all edition 2018.
- `libc` has lib, test, and custom-build targets, edition 2015, with feature definitions such as `default`, `std`, and `rustc-dep-of-std`.
- `workspace_members` contains only the local `hello-world` package.
- `resolve.nodes` records the `hello-world` dependency on `libc` and active `libc` features `default` and `std`.
- `target_directory`, `workspace_root`, package manifests, and target source paths use `$ROOT$` placeholders.

## Control Flow

The Cargo metadata parser turns the json into a `CargoWorkspace`. `cargo_to_crate_graph` creates crates for all usable local targets and the library target of the external dependency. Local bin/example/test crates depend on the local lib crate; all local targets depend on `libc`. The external `libc` test and build-script targets are not represented in the expected project graph because non-workspace members are reduced to library targets.

## Dependencies

The fixture depends on Cargo metadata format version 1 and project-model's Cargo metadata decoding. It also feeds expected outputs such as `cargo_hello_world_project_model.txt` and the cfg override variants in the same output directory.

## Integration Points

This metadata file integrates Cargo package discovery with crate graph lowering, environment variable injection, feature cfg calculation, dependency edge creation, workspace-member detection, and external registry package handling. It is the source data behind the Cargo hello-world rendered crate graph snapshots.

## Risks

Changes in Cargo metadata shape or target filtering can change the rendered graph. The local package name contains a dash, so display/crate name normalization must preserve canonical package names while using underscore crate names. External package target filtering must avoid adding `libc` tests or build scripts as ordinary dependencies. Feature propagation must keep active `default` and `std` separate from the larger potential feature set.

## Test and Build Signals

Expected snapshots should show five graph crates: four local `hello-world` targets and one external `libc` lib. Local crates should carry version `0.1.0`, `CARGO_*` package env vars, `rust_analyzer`, and `test`. `libc` should carry version `0.2.98`, origin `Library`, active cfgs `feature=default` and `feature=std`, and potential cfgs for all declared features.
