# Research: sources/rust/src/bootstrap/src/core/config/toml/mod.rs

## Purpose
This file defines the raw `bootstrap.toml` intermediate representation and the logic for loading, parsing, and merging TOML from the main config, included files, profiles, command-line overrides, and downloaded builder configs.

## Important APIs/Data Structures
- `TomlConfig` mirrors top-level TOML structure with optional `build`, `install`, `llvm`, `gcc`, `rust`, `target`, `dist`, `profile`, `include`, and flattened `change_id`.
- `impl Merge for TomlConfig` layers sections and target maps according to `ReplaceOpt`.
- `BUILDER_CONFIG_FILENAME` is `"builder-config"`, the embedded config file in downloaded artifact overlays.
- `Config::get_builder_toml` reads a downloaded builder config from `out/<host>/<build_name>/builder-config`.
- `Config::get_toml` and `Config::get_toml_inner` read TOML files and deserialize through `toml::Value` first to reduce monomorphization.

## Control Flow
`get_toml_inner` reads a file, parses it into `toml::Value`, then deserializes `TomlConfig`. On errors, it tries to extract `change-id` and print recent change guidance. `TomlConfig::merge` merges top-level sections, then target-specific maps, then recursively processes `include` entries. Includes are canonicalized relative to the parent config path, tracked in `included_extensions`, and merged with `ReplaceOpt::IgnoreDuplicate` so parent config wins over included config.

## Dependencies
The file depends on the per-section TOML modules, `serde`, `Config`, `HashMap`, `HashSet`, `Path`, `PathBuf`, filesystem helpers, `exit`, and the shared `Merge`/`ReplaceOpt` types.

## Integration Points
This is the hub for all TOML section files. `download.rs` uses `get_builder_toml` for CI rustc/LLVM compatibility checks. Config tests exercise include precedence, include cycles, absolute/relative includes, profile interactions, and unknown-field behavior.

## Risks
Include processing is recursive and must preserve precedence while avoiding cycles. Canonicalization errors are fatal. Because unknown fields are denied, schema updates must be intentional and documented. The `change-id` fallback path is only advisory but important for developer ergonomics after config breakage.

## Test/Build Signals
`test_precedence_of_includes`, direct and indirect cycle tests, absolute/relative include tests, and include-over-profile tests cover the main merge behavior. Any `bootstrap.toml` parse at `x.py` startup exercises this module.
