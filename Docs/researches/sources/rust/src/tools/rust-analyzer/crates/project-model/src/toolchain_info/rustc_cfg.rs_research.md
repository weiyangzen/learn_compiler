# Research: sources/rust/src/tools/rust-analyzer/crates/project-model/src/toolchain_info/rustc_cfg.rs

## Purpose
This file queries built-in Rust cfg flags for the active host or target platform, returning them as `cfg::CfgAtom` values for rust-analyzer's cfg evaluation.

## Important APIs and Data Structures
- `get(QueryConfig, target, extra_env) -> Vec<CfgAtom>` is the public query.
- `rustc_print_cfg` runs either Cargo-mediated `cargo rustc -- --print cfg` style commands or direct `rustc --print cfg`.
- A hard-coded list of unstable cfgs is appended because standard library sources gate on them.

## Control Flow
`get` enters a tracing span, calls `rustc_print_cfg`, logs and returns an empty vector on command failure, appends unstable cfg strings, parses all cfg lines with `crate::parse_cfg`, and logs parse failures. `rustc_print_cfg` first tries Cargo for `QueryConfig::Cargo`, using nightly override and unstable options so Cargo configuration is honored; if that fails, it falls back to direct rustc. `QueryConfig::Rustc` goes directly to rustc.

## Dependencies
The file depends on `anyhow`, `cfg::CfgAtom`, `rustc_hash::FxHashMap`, `toolchain::Tool`, `QueryConfig`, and `utf8_stdout`.

## Integration Points
The resulting cfg atoms become part of project workspace cfg options during crate graph construction. Cargo-mediated querying integrates with sysroot tool selection and project-specific Cargo configuration.

## Risks
Returning an empty vector on failure degrades analysis silently apart from logs. The unstable cfg list is hard-coded and may drift from rustc. Cargo fallback behavior may ignore project-specific configuration if Cargo invocation fails. `parse_cfg` requires valid quoted key-value formatting.

## Test and Build Signals
Local tests query cfgs through both `QueryConfig::Cargo` and `QueryConfig::Rustc` and assert nonempty results. Runtime signals include tracing warnings for Cargo/rustc failures and parsed cfg lists.
