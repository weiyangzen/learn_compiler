# Research: sources/rust/src/tools/rust-analyzer/crates/project-model/test_data/output/cargo_hello_world_project_model_with_selective_overrides.txt

## Purpose

`cargo_hello_world_project_model_with_selective_overrides.txt` is a rendered Cargo crate graph snapshot for the hello-world fixture under selective cfg override settings. In the listed fixture state it is equivalent to the baseline Cargo output, documenting that the selective override configuration does not affect these crate names.

## Important APIs and Data Structures

- The output contains the same five `CrateBuilder` entries as the baseline Cargo hello-world graph.
- Local `hello-world` target crates retain `rust_analyzer`, `test`, and `true`.
- External `libc` retains active feature cfgs `default` and `std`, plus its full potential feature cfg set.
- Dependency edges and `CARGO_*` env entries match the baseline.

## Control Flow

The underlying flow is still `cargo_to_crate_graph`. Cfg overrides are applied per package name after local workspace cfg injection, but the selective override setup represented by this expected output leaves `hello-world` and `libc` unchanged. The snapshot therefore protects non-matching override behavior.

## Dependencies

This file depends on the same Cargo metadata fixture and crate graph renderer as `cargo_hello_world_project_model.txt`, plus test configuration for selective cfg overrides. Its equality with the baseline is itself a meaningful test signal.

## Integration Points

The snapshot integrates `CfgOverrides::apply` with Cargo crate graph construction. It verifies that selective overrides do not accidentally apply globally and do not alter unrelated local or external crates.

## Risks

An override matching bug could remove or add cfgs to crates that should not be selected. Because this file intentionally mirrors the baseline, accidental edits may be hard to spot without comparing to the baseline output. If package naming or canonicalization changes, previously non-matching overrides may start matching.

## Test and Build Signals

The expected signal is no diff from `cargo_hello_world_project_model.txt`. The graph should still have five crates, local crates should keep `test`, and `libc` should keep `feature=default` and `feature=std`.
