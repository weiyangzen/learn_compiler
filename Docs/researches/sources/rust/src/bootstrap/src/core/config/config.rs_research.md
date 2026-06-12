# Research: sources/rust/src/bootstrap/src/core/config/config.rs

## Purpose

This file defines the central bootstrap `Config` type and the top-level configuration construction pipeline. It merges command-line flags, environment state, `bootstrap.toml`, included TOML files, default profiles, git metadata, stage0 metadata, downloaded toolchain state, and target-specific settings into one runtime configuration object used by the rest of bootstrap.

The module also owns several policy decisions: stage defaults by subcommand, when CI rustc or CI LLVM can be reused, how submodules are managed, how target LLVM/linker settings are interpreted, and how user-facing config parse errors are reported.

## Important APIs and Data Structures

- `RUSTC_IF_UNCHANGED_ALLOWED_PATHS` lists git pathspec exclusions that should not invalidate `rust.download-rustc = "if-unchanged"`. The entries intentionally use `:!` git pathspec syntax.
- `Config` is a large public struct aggregating build, install, rust, LLVM, GCC, dist, target, toolchain, path, command, CI, and git fields. It is not deserialized directly; it is assembled from parsed TOML sections and flags.
- `Config::parse` is the public entry point and calls `parse_inner` with `Config::get_toml`.
- `Config::parse_inner` is the core constructor. It destructures `Flags`, loads and postprocesses TOML, applies precedence rules, validates combinations, computes defaults, initializes tool paths, and returns `Config`.
- Query methods such as `dry_run`, `is_running_on_ci`, `is_explicit_stage`, `test_args`, `args`, `bindir_relative`, `libdir_relative`, `download_rustc`, `download_rustc_commit`, `submodules`, `sanitizers_enabled`, `profiler_enabled`, `enabled_codegen_backends`, `default_codegen_backend`, `jemalloc`, `rpath_enabled`, `llvm_libunwind`, `split_debuginfo`, `is_host_target`, `is_system_llvm`, and `is_rust_llvm` expose computed policy to build steps.
- Helper functions `compute_src_directory`, `load_toml_config`, and `postprocess_toml` handle source root inference, config file selection, profile inclusion, include merging, and `--set` override parsing.
- Download and git helpers include `download_ci_rustc_commit`, `check_path_modifications_`, `parse_download_ci_llvm`, `has_changes_from_upstream`, `update_submodule`, `git_info`, `submodules_`, `is_system_llvm`, `ci_llvm_root`, and `read_file_by_commit`.
- Error hinting uses `bad_config`, `WouldBeValidFor`, `join_oxford_comma`, and `find_correct_section_for_field` to produce targeted advice for unknown TOML fields.

## Control Flow

`Config::parse_inner` begins by destructuring every `Flags` field, which forces new flag fields to be consciously handled. It creates an `ExecutionContext`, determines dry-run state, computes the source root, and loads TOML from `--config`, `RUST_BOOTSTRAP_CONFIG`, local/root `bootstrap.toml`, or legacy `config.toml`.

`postprocess_toml` then applies tarball defaults, reverse-ordered includes, named profile defaults from `src/bootstrap/defaults`, and `--set` overrides. Includes are merged with duplicate protection, while explicit `--set` values override earlier configuration.

The constructor destructures TOML sections (`build`, `install`, `rust`, `llvm`, `dist`, `gcc`) into local variables, resolves host and target triples, computes the output directory, obtains stage0 metadata, validates supplied stage0 rustc/cargo versions outside tests, constructs a `DownloadContext`, and locates or downloads initial `rustc`, `cargo`, `rustdoc`, and optionally `rustfmt`.

Next it reads channel and git information, decides whether CI rustc can be used, warns or disables incompatible debug-assertion cases, and can override the channel to match downloaded CI rustc artifacts. Target-specific TOML is then converted into `Target` values, including tools, linkers, LLVM config paths, split debuginfo, codegen backends, sanitizer/profiler settings, and per-target runtime options.

CI LLVM selection is computed after target config parsing. If CI LLVM is enabled, the host target config is rewritten to point at downloaded `llvm-config` and `FileCheck`. Default Linux linker overrides may enable LLD automatically for configured host targets, subject to explicit user overrides and external LLVM restrictions.

The stage is selected by subcommand, flags, config stage fields, and whether CI rustc is active. Stage-zero restrictions are enforced for build/check/doc/clippy/dist/install/test unless the relevant local rebuild or compiletest allowance is set. Additional validations reject unsupported flag combinations such as `--compile-time-deps` outside `check`.

Finally, `Config` is built with computed defaults for docs, LLVM, rust codegen, debuginfo, warnings, git info for in-tree tools, install directories, submodule policy, path skips, target lists, and runtime flags.

## Dependencies

This module depends on TOML section types from `crate::core::config::toml`, including `Build`, `Install`, `Rust`, `Llvm`, `Dist`, `Gcc`, `Tool`, `Target`, and `TomlTarget`.

It uses command-line and core config types from `crate::core::config::flags`, `target_selection`, and related enums such as `Color`, `Warnings`, `Subcommand`, `TargetSelectionList`, `CompilerBuiltins`, `DebuginfoLevel`, `DryRun`, `GccCiMode`, `LlvmLibunwind`, `RustcLto`, `SplitDebuginfo`, `StringOrBool`, and `threads_from_config`.

Download and environment behavior depends on `crate::core::download::{DownloadContext, download_beta_toolchain, is_download_ci_available, maybe_download_rustfmt}` and `build_helper` modules for CI environment, git freshness, stage0 metadata, and process exit handling.

Git and command execution depend on `crate::utils::channel`, `crate::utils::exec::{ExecutionContext, command}`, `crate::utils::helpers`, `build_helper::git::{GitConfig, PathFreshness, check_path_modifications}`, and the repository-level `GitInfo` type.

LLVM behavior depends on `crate::core::build_steps::llvm`, `LLVM_INVALIDATION_PATHS`, and `check_ci_llvm`.

## Integration Points

`Config` is the primary public interface consumed by bootstrap build steps, the builder, download logic, git/submodule management, LLVM setup, target-specific compilation logic, install/dist paths, and test planning.

The parser integrates with `Flags` precedence. CLI flags and `--set` overrides intentionally dominate TOML, while TOML profiles and includes provide reusable defaults.

`DownloadContext::from(self)` is used by several methods to connect computed config state back into download and git freshness routines.

The target config map is an integration layer between `bootstrap.toml` target sections and later code that asks whether LLVM is system-provided, which codegen backends are enabled, whether sanitizers/profilers are built, and which runtime/linker options apply.

Submodule integration is centralized through `Config::submodules`, `Config::update_submodule`, and `update_submodule`, which respect tarballs, explicit `build.submodules`, and git repository state.

The module's error reporting integrates with `TomlConfig::deserialize` to detect unknown fields and suggest valid sections by probing dummy TOML inputs.

## Risks

`Config::parse_inner` has a very large responsibility surface. New flags or TOML fields must be threaded through destructuring, precedence, validation, defaults, and the final `Config` initializer; missing one part can silently produce incorrect bootstrap behavior.

The CI rustc and CI LLVM decisions rely on git freshness, allowed pathspecs, CI environment detection, stage0 metadata, and LLVM assertion compatibility. Small changes can make bootstrap either skip necessary rebuilds or rebuild more than expected.

Target LLVM/linker handling has several subtle incompatibilities: host `llvm-config` is incompatible with `download-rustc`, LLD cannot be enabled with external host LLVM, and Linux default-linker overrides only apply to relevant host targets.

Dry-run mode changes paths and avoids some downloads, but some queries such as `llvm_link_shared` still have special behavior to avoid reading missing downloaded artifacts.

`download_rustc_commit` uses a static `OnceLock`, so its runtime decision is process-global after initialization. Tests and callers must account for the fact that separate `Config` values can share this memoized result for the download operation itself.

`update_submodule` runs potentially destructive git cleanup inside submodule directories after stashing local changes. It is gated by config and repository checks, but changes to those gates carry data-loss risk.

The config error hint logic probes deserialization with synthetic values. It is useful for common unknown-field mistakes, but it may be incomplete for fields whose type rejects `0` even in the correct section.

## Test and Build Signals

The adjacent builder tests exercise many public effects of this file by constructing `Config` through `TestCtx` and `ConfigBuilder`, including stage defaults, `--set` overrides, CI rustc invalidation, CI LLVM path resolution, and host/target behavior.

Direct config tests should focus on precedence, TOML include/profile merging, stage-zero validation, target section parsing, download-rustc and download-ci-llvm combinations, submodule policy, and unknown-field diagnostics.

Build-time signals include successful bootstrap command planning, absence of unexpected warnings or panics for valid configs, expected exits for invalid stage or flag combinations, and stable git freshness decisions for CI artifact reuse.

