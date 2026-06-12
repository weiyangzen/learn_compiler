# Research: sources/rust/src/tools/rust-analyzer/crates/project-model/test_data/output/cargo_hello_world_project_model_with_wildcard_overrides.txt

## Purpose

`cargo_hello_world_project_model_with_wildcard_overrides.txt` is a rendered Cargo crate graph snapshot for the hello-world fixture under wildcard cfg overrides. It validates that a global override can remove `test` from all local Cargo target crates while preserving the rest of the graph.

## Important APIs and Data Structures

- The output contains five `CrateBuilder` entries: four local `hello-world` targets and one external `libc` lib.
- Local crates retain `rust_analyzer` and `true` but omit `test`.
- Dependencies, origins, versions, display names, proc-macro cwd values, and env entries otherwise match the baseline Cargo graph.
- The external `libc` crate retains active feature cfgs `feature=default` and `feature=std`.

## Control Flow

`cargo_to_crate_graph` first injects local workspace cfgs, including `test` when enabled, then applies wildcard cfg overrides. The rendered result shows the override removing `test` from each local target crate. Since `libc` is not a local workspace member and does not have `test` in the baseline cfg options, its active feature cfgs are unchanged.

## Dependencies

This output depends on the Cargo metadata fixture, cfg override test setup, and crate graph debug formatting. It is compared against both the baseline graph shape and the expected wildcard cfg delta.

## Integration Points

The file tests the integration between wildcard cfg override application and Cargo graph construction. It is important for user configuration paths that globally add or remove cfg atoms from rust-analyzer's project model.

## Risks

Wildcard overrides must be broad enough to affect every intended crate but not mutate unrelated graph fields. Removing `test` changes analysis of `#[cfg(test)]` code, so an accidental wildcard override can hide test-only items. Snapshot churn can also occur if cfg ordering changes.

## Test and Build Signals

The key signal is that local crate cfg options contain `rust_analyzer` and `true` but no `test`. The rest of the five-crate graph should remain structurally identical to the baseline, including local dependency edges and `libc` feature cfgs.
