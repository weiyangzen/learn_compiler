# Research: sources/rustup/tests/suite/cli_exact.rs

## Purpose

This integration test file verifies exact rustup CLI output for update, check, default, override, target, missing toolchain, and component edge cases. It uses mock distribution scenarios and snapbox snapshots to lock down stdout, stderr, exit codes, and redactions.

## Important APIs/Data Structures

- `CliTestContext` creates isolated rustup CLI environments.
- `Scenario` selects mock distribution states such as `SimpleV2`, `ArchivesV2_2015_01_01`, `ArchivesV2TwoVersions`, `MissingComponentMulti`, and `None`.
- `Config::expect` and `expect_with_env` execute commands and return `Assert`.
- Test constants `CROSS_ARCH1`, `CROSS_ARCH2`, `MULTI_ARCH1`, and `this_host_tuple` provide deterministic target names.
- `raw::write_file` and `raw::remove_dir` create toolchain files or remove override directories for edge cases.

## Control Flow

Each `#[tokio::test]` creates a fresh context, runs rustup commands, and chains `Assert` methods for status and exact snapshot output. Some tests temporarily switch distribution servers with `with_dist_dir`, or advance a mutable channel with `set_current_dist_date`, to model updates becoming available or components disappearing.

The update tests install toolchains and verify installed component lists. Check tests compare up-to-date, update-available, and self-update statuses including exit code `100`. Override tests add, remove, list, and clean nonexistent directory overrides. Target tests add cross targets and validate list output. Missing toolchain tests check auto-install-disabled suggestions and custom/linked toolchain errors.

## Dependencies

The file depends on the rustup test harness, mock distribution scenarios, snapbox inline snapshots, async Tokio tests, temp directories, and raw filesystem helpers. It indirectly exercises toolchain resolution, manifest handling, self-update checks, override DB behavior, and target/component commands.

## Integration Points

These tests are high-level consumers of `clitools.rs`, `dist.rs`, `toolchain.rs`, `toolchain/distributable.rs`, and `toolchain/names.rs`. They are particularly important for user-visible CLI contract stability because they assert exact formatting and message content.

## Risks

Exact snapshots are intentionally brittle: harmless wording, spacing, sorting, or redaction changes can fail tests. Scenario date switching relies on hard-linked mock manifest files, so distribution builder changes can alter many tests. Windows-specific path formatting and directory removal behavior require conditional handling, as seen in ignored or formatted override tests.

## Test/Build Signals

The file is itself a test signal. Failures identify changed CLI contracts for install/update/check/default/override/target flows. Exit code mismatches, missing redactions, changed component lists, and unavailable-component backtracking output are the most important diagnostics.
