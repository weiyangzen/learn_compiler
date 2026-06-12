# Research: sources/rust/src/tools/rust-analyzer/crates/project-model/src/toolchain_info/target_tuple.rs

## Purpose
This file discovers the active Rust target tuple or tuples for a project, respecting explicit configuration, Cargo config `build.target`, or falling back to the rustc host tuple.

## Important APIs and Data Structures
- `get(QueryConfig, target, extra_env) -> anyhow::Result<Vec<String>>` returns target tuples.
- `rustc_discover_host_tuple` parses `rustc -vV` output for the `host: ` field.
- `cargo_config_build_target` and `parse_toml_cargo_config_build_target` extract `build.target` from `CargoConfigFile`.

## Control Flow
If an explicit target argument is provided, `get` returns it immediately. In Cargo mode, it first tries to parse targets from the loaded Cargo config. If none are found, or in Rustc mode, it runs `rustc -vV` through the sysroot-selected rustc command and returns the host tuple as a single-element vector. Cargo config parsing accepts either a string or array. Entries ending in `.json` are resolved relative to the origin config root when origin data is available.

## Dependencies
The file depends on `anyhow`, `rustc_hash::FxHashMap`, `toolchain::Tool`, `Sysroot`, `CargoConfigFile`, `QueryConfig`, `utf8_stdout`, and `toml` value access.

## Integration Points
Discovered targets feed metadata filtering, rustc cfg queries, target data queries, and workspace configuration. `CargoConfigFileReader::get_origin_root` is used to match Cargo's handling of relative custom target JSON paths.

## Risks
Cargo config parsing depends on spanned origin data and `toml::de::DeValue` internals. Invalid `build.target` shapes are logged and ignored, falling back to host. Missing `host:` in rustc output is an error. Arrays can include custom JSON targets whose paths need correct origin resolution.

## Test and Build Signals
Local tests assert that both Cargo and Rustc query modes return successfully. Additional confidence comes from Cargo config reader tests that cover origin path extraction.
