# Research: sources/rust/src/tools/rust-analyzer/crates/project-model/src/env.rs

## Purpose
This file reconstructs Cargo-like environment variables for crates and merges `.cargo/config` env entries with rust-analyzer's extra environment configuration.

## Important APIs and Data Structures
- `inject_cargo_package_env` fills `base_db::Env` with `CARGO_MANIFEST_*` and `CARGO_PKG_*` values derived from `PackageData`.
- `inject_cargo_env` sets the `CARGO` variable to the selected Cargo path.
- `inject_rustc_tool_env` sets `CARGO_CRATE_NAME` for a target, normalizing hyphens to underscores.
- `cargo_config_env` returns an `Env` built from extra env vars plus `[env]` entries in an optional `CargoConfigFile`.

## Control Flow
Package env injection reads manifest directory, version components, package metadata, and optional license/readme/rust-version fields. Config env loading starts with explicitly supplied extra env values that are `Some`. It then reads the Cargo config, finds the `env` table, and handles each entry. Plain string entries do not override existing extra env or process env. Table entries require `value`, respect `force`, use process/extra env when not forced, and resolve `relative = true` values against the config origin root when available.

## Dependencies
The file depends on `base_db::Env`, `paths::Utf8Path`, `rustc_hash::FxHashMap`, `PackageData`, `TargetKind`, `CargoConfigFile`, and `toml::de::DeValue`.

## Integration Points
The generated environment is used when creating crate graph data and when invoking tools through workspace/sysroot logic. `cargo_config_env` connects `CargoConfigFileReader::get_origin_root` to Cargo-compatible relative env path behavior.

## Risks
Cargo environment behavior is reimplemented and may drift from Cargo. Several variables are explicitly missing, including `CARGO_BIN_NAME` and `CARGO_BIN_EXE_<name>`. The `inject_rustc_tool_env` executable-specific handling is a FIXME. Config entries with invalid shape are skipped, so malformed config can silently lose env values.

## Test and Build Signals
`parse_output_cargo_config_env_works` covers relative values, invalid relative bools, unset extra env, forced and unforced values, overwritten values, and plain string entries. `cargo_config_env_respects_process_env` verifies process-env precedence and forced override behavior.
