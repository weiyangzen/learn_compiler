# Research: sources/rustup/tests/suite/cli_rustup.rs

## Purpose
This is the main integration-test file for the modern rustup CLI. It validates toolchain installation and update flows, target/component management, defaults and overrides, `show` and `toolchain list` output, custom linked toolchains, proxy behavior, `rust-toolchain` and `rust-toolchain.toml` semantics, documentation lookup, non-UTF-8 argument handling, host compatibility checks, and missing-manifest diagnostics.

## Important APIs and Data Structures
- `CliTestContext` is the primary command harness, with `with_dist_dir` and `change_dir` used to simulate dist-server time changes and nested project directories.
- `Scenario` values model distribution states including `None`, `SimpleV2`, archive dates, multi-host data, host disappearance, and unavailable components.
- Constants `CROSS_ARCH1`, `CROSS_ARCH2`, `MULTI_ARCH1`, and `this_host_tuple()` define host and target cases.
- `for_host!` constructs host-specific paths in rustup home.
- `raw::write_file` and `raw::symlink_dir` build local override files and custom toolchain links.
- `topical_doc_data::test_cases()` supplies expected documentation subpaths.
- `snapbox::str!` snapshots define CLI output contracts.

## Control Flow
Most tests create an isolated context, run one or more `rustup` commands, and then assert command output or filesystem state. The top of the file checks update summaries for stable, beta, nightly, quiet mode, unchanged toolchains, no channels, zstd downloads, default selection, and non-host toolchains.

Target and component sections add, remove, and list host and cross targets, including explicit `--toolchain` forms. Custom toolchain and proxy sections link external toolchain paths, validate fallback cargo behavior, and ensure recursive cargo calls re-enter rustup proxies rather than accidentally executing toolchain binaries from PATH.

Show/list sections assert the rendered active toolchain state under defaults, no default, command overrides, directory overrides, file overrides, multiple installed toolchains, and multiple installed targets. Later tests exercise installation aliases, toolchain uninstall sequencing, component add/remove by target tuple and renamed component names, best-effort multi-remove behavior, and invalid component diagnostics.

The override-heavy region verifies precedence among default, `rust-toolchain`, directory override, `RUSTUP_TOOLCHAIN`, and `+toolchain`; absolute path toolchains are supported while relative path toolchains are rejected. TOML override tests cover `channel`, `path`, `components`, `targets`, `profile`, invalid combinations, duplicate files, archive channels, custom linked toolchains, and auto-install of missing components/targets. Final sections validate docs lookup, non-UTF-8 arguments/toolchain names, disappearing host targets, Unix fallback settings, incompatible host installs, TOML-only parsing, and missing manifest help.

## Dependencies
- Tokio async tests and the rustup test harness.
- The mock dist-server fixture model, including version/date-specific archives and component manifests.
- `snapbox` for exact CLI output assertions with redaction support.
- Filesystem APIs for creating override files, custom toolchains, symlinks, and missing-manifest conditions.
- Platform-specific APIs for non-UTF-8 argument construction and Unix fallback settings.

## Integration Points
This file exercises nearly every user-facing rustup CLI path and its integration with persistent settings, installed toolchain manifests, component databases, proxy dispatch, documentation files, environment variables, and distribution metadata. It is especially important for the override resolver because it checks both actual proxy execution and `rustup show active-toolchain` explanations.

## Risks
- The file is large and snapshot-heavy, so updates to formatting or diagnostic text can cause many failures.
- Many tests rely on specific mock versions and dates; fixture drift can alter expected update summaries.
- Override precedence is subtle, and small resolver changes can break proxy execution, active-toolchain display, or install-time behavior differently.
- Path toolchain handling has security and correctness risks around relative paths, ignored options, and invalid names.
- Non-host and cross-target tests are sensitive to platform conditionals and host tuple normalization.
- Tests for custom toolchains without component files encode tolerance for incomplete external toolchain layouts.

## Test and Build Signals
Passing this file is a high-confidence signal that rustup's main CLI command surfaces work against the mock dist server. Failures point to regressions in update/install semantics, target/component bookkeeping, override resolution, proxy dispatch, output UX, `rust-toolchain.toml` parsing, documentation lookup, host compatibility checks, or broken-toolchain diagnostics.
