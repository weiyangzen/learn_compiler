# Research: sources/rustup/src/test/clitools.rs

## Purpose

This file is the central CLI test harness for rustup. It creates isolated test homes, cargo homes, work directories, proxy binaries, mutable or cached mock distribution servers, and self-update roots, then exposes helpers for running rustup commands and asserting exact output. It also defines distribution scenarios used by many integration tests to simulate channel history, unavailable components, multi-host manifests, and self-update behavior.

## Important APIs/Data Structures

- `Config` stores all per-test filesystem roots and environment values: executable directory, mutable and constant dist dirs, `RUSTUP_HOME`, `CARGO_HOME`, fake home, custom toolchain directory, current workdir, and optional update root.
- `Assert` wraps `SanitizedOutput` and offers snapshot assertions for stdout/stderr/status, including redaction support for version, host tuple, cross targets, and compiler tool names.
- `Scenario` enumerates mock distribution layouts such as `SimpleV2`, `ArchivesV1`, `UnavailableRls`, `MissingComponentMulti`, and `BetaTag`.
- `CliTestContext` and `SelfUpdateTestContext` provide ready-to-use test environments.
- `WorkDirGuard`, `DistDirGuard`, and `UpdateServerGuard` temporarily switch working directory, dist server, or update server state.
- `Output` carries raw byte output from a process; `SanitizedOutput` converts it to UTF-8 strings.
- `mock_bin` compiles and caches the shared mock executable from `mock_bin_src.rs`.

## Control Flow

`CliTestContext::new` writes the selected `Scenario` into a mutable dist directory, then calls `setup_test_state`. Setup normalizes environment variables, creates temporary roots, hard-links the built `rustup-init` executable into `rustup`, proxy names, and helper names, configures default host and self-update mode, and builds two custom toolchain directories.

Command execution flows through `Config::expect` or `expect_with_env` into `Config::run`. `allow_inprocess` decides whether to call `run_inprocess` through `rustup_mode::main` with a `TestProcess`, or `run_subprocess` through `std::process::Command`. Subprocess execution is guarded by `CMD_LOCK` to avoid text-file-busy races while test setup is hard-linking executables.

`Scenario::write_to` maps a scenario to a list of `Release` values and manifest versions, writes a `MockDistServer`, and then links archive manifests into channel/version aliases.

## Dependencies

The harness depends on `snapbox` for snapshot comparison and redaction, `tempfile` for isolation, `enum_map` for cached scenario storage, `url` for file URLs, and rustup internals such as `cli::rustup_mode`, `process::TestProcess`, `utils`, and the local mock dist and installer builders.

## Integration Points

Integration tests call `CliTestContext::new`, then use `config.expect`, `config.expect_with_env`, `config.cmd`, `config.env`, and `set_current_dist_date`. Distribution tests depend on `mock_bin` and `hard_link`. Self-update tests use `with_update_server` or `SelfUpdateTestContext::new` to construct a file-backed `RUSTUP_UPDATE_ROOT`.

## Risks

The file mutates process-wide environment variables in test setup, so assumptions about idempotence and no concurrent conflicting mutation are important. In-process tests skip process-level behavior, so `allow_inprocess` must remain conservative for proxies, self-update, `rustup run`, and version checks. Hard-link accounting is platform-sensitive, especially on NTFS. Snapshot redactions can hide useful details if too broad or fail when new environment-specific output is introduced.

## Test/Build Signals

Signals are mainly integration-test outcomes and snapshot diffs. Failures usually appear as `Assert` snapshot mismatches, nonzero status from `expect(...).is_ok()`, ETXTBSY retries or panics in `run_subprocess`, missing mock executable compilation from `mock_bin`, or incorrect scenario behavior in tests that call `set_current_dist_date`.
