# Research: sources/rust/src/tools/rust-analyzer/crates/project-model/src/toolchain_info/target_data.rs

## Purpose
This file queries rustc target data layout and architecture information through `rustc --print target-spec-json`, converting the result into `base_db::target::TargetData`.

## Important APIs and Data Structures
- `Arch` deserializes known target architectures `wasm32` and `wasm64`, mapping everything else to `Other`.
- `TargetSpec` deserializes `data-layout` and `arch` from rustc JSON.
- `get(QueryConfig, target, extra_env) -> anyhow::Result<target::TargetData>` runs the query and parses the result.

## Control Flow
`get` defines common `--print target-spec-json` arguments and a parser closure. In Cargo mode it tries `cargo rustc -Z unstable-options --print target-spec-json`, passing `--target` when supplied and setting `RUSTC_BOOTSTRAP=1`; on failure it logs and falls back to direct rustc. Direct rustc mode sets `RUSTC_BOOTSTRAP=1`, passes `-Z unstable-options`, applies the target if any, and parses stdout JSON into target data.

## Dependencies
The file depends on `anyhow`, `base_db::target`, `serde_derive::Deserialize`, `rustc_hash::FxHashMap`, `toolchain::Tool`, `Sysroot`, `QueryConfig`, and `utf8_stdout`.

## Integration Points
The result is stored on `ProjectWorkspace` as target data for layout-sensitive analysis. Cargo-mediated querying allows Cargo config and target settings to influence the resolved target spec.

## Risks
`target-spec-json` is unstable and requires bootstrap/unstable options. JSON shape changes or unexpected rustc output cause parse errors. Only wasm architectures are classified specially; all other architectures collapse to `Other`, which is intentional but limits downstream precision.

## Test and Build Signals
Local tests assert that both Cargo and direct rustc query modes return `Ok`. Runtime signals include parse errors, command context errors, and tracing warnings when Cargo fallback is used.
