# Research: sources/rust/src/bootstrap/src/core/config/mod.rs

## Purpose
This file is the entry point for bootstrap configuration. It re-exports the core `Config` implementation, declares the `flags`, `target_selection`, and `toml` submodules, and defines shared configuration primitives used by the TOML schema and final parsed config.

## Important APIs/Data Structures
- `define_config!` generates a TOML section struct, a `Merge` implementation, and a trimmed `serde::Deserialize` implementation. It is the central schema macro used by the TOML section files.
- `check_ci_llvm!` is an assertion helper for options that must not be present when `download-ci-llvm` is active.
- `Merge` defines how config fragments are combined with `ReplaceOpt`.
- `CompilerBuiltins` models whether optimized compiler-builtins are Rust-only, built from LLVM compiler-rt sources, or linked from a provided library.
- `DebuginfoLevel` deserializes either legacy integer values or string values and formats into `-C debuginfo` compatible strings.
- `StringOrBool` and `StringOrInt` support untagged TOML compatibility forms.
- `LlvmLibunwind`, `SplitDebuginfo`, `DryRun`, `RustcLto`, and `GccCiMode` capture shared option domains.
- `threads_from_config` maps `0` to available parallelism and otherwise returns the configured thread count.

## Control Flow
TOML section files invoke `define_config!`; the macro emits duplicate-field detection during deserialization and section-level merge logic. Merge behavior is selected by `ReplaceOpt`: ignore duplicates for lower-precedence includes, override for explicit overrides, or error for duplicate definitions.

Custom deserializers normalize legacy and user-friendly forms. `DebuginfoLevel` accepts `0`, `1`, `2` and string variants; `CompilerBuiltins` accepts booleans or a path string; `RustcLto`, `LlvmLibunwind`, and `SplitDebuginfo` parse from strings.

## Dependencies
The file depends on `serde`, `serde_derive`, `build_helper::exit`, and crate-level aliases such as `Display`, `FromStr`, and `PathBuf`. It re-exports `TargetSelection`, `ChangeId`, `BootstrapOverrideLld`, `Target`, and `BUILDER_CONFIG_FILENAME` for other bootstrap modules.

## Integration Points
All `core/config/toml/*.rs` schema files depend on `define_config!`, `Merge`, and `ReplaceOpt`. `download.rs`, `sanity.rs`, and many build steps consume the shared enums exported here. The `Config` implementation from the sibling `config` module is publicly re-exported through this module.

## Risks
The macro is hand-written serde logic; changes must preserve unknown-field, duplicate-field, and merge behavior. The macro exits the process outside tests for duplicate config when `ErrorOnDuplicate` is selected, so errors are user-visible and should stay clear. Compatibility enums support old forms; tightening parsers can break existing `bootstrap.toml` files.

## Test/Build Signals
`config/tests.rs` exercises unknown-field rejection, duplicate override handling, `rust.optimize`, `rust.bootstrap-override-lld`, `std-features`, `jobs` precedence, and include precedence. Because this module affects bootstrap startup, failures usually surface early when running any `x.py` command or bootstrap unit test.
