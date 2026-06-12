# Research: sources/rustup/tests/suite/cli_self_upd.rs

## Purpose
This file tests rustup self-install, self-uninstall, self-update, reinstall, proxy setup, and installer option behavior. It is the end-to-end coverage for rustup managing its own binaries and shims in cargo home.

## Important APIs and Data Structures
- `setup_empty_installed` installs rustup with no default toolchain and no PATH modification for uninstall-focused tests.
- `setup_installed` installs rustup with the default toolchain under `Scenario::SimpleV2`.
- `SelfUpdateTestContext::new(TEST_VERSION)` creates a self-update distribution server with a controlled release version.
- `TOOLS` and `DUP_TOOLS` define expected installed proxy names.
- `calc_hash` verifies that the rustup binary actually changes after update.
- `output_release_file` mutates release metadata for no-change and bad-schema cases.
- `RegistryGuard`, `RegistryValueId`, and `windows_registry::Value` support Windows registry assertions.
- `retry` with Fibonacci jitter waits for asynchronous cleanup of temporary self-delete garbage files.

## Control Flow
Install tests run `rustup-init` and assert installed shims, executable permissions or file presence, relative symlink targets where applicable, idempotent reinstall, and cargo-home creation. Uninstall tests install first, invoke `rustup self uninstall -y`, then verify proxies, rustup home, and cargo home are removed; they also cover missing binaries, missing rustup home, not-installed errors, deleting the currently running rustup binary, and delayed garbage cleanup.

Self-update tests install rustup from a controlled context, run `rustup self update` or auto-self-update through `rustup update`, and verify output, release metadata handling, binary hash changes, stale updater cleanup, 404 failures, bogus versions, bad release schema errors, no-change output, and post-update usability. Reinstall and installer-option tests verify compatibility with `rustup-setup`, existing-install behavior, default toolchain selection, no-stdin failures, renamed downloaded binaries, component/target installer flags, minimal profile, and proxy creation after install/update.

## Dependencies
- Rustup test harness scenarios and self-update fixture server.
- Filesystem operations for copying, renaming, deleting, hashing, and checking proxy files.
- Platform-specific executable suffixes and Unix executable-mode checks.
- Windows registry helpers for PATH and installed-program version behavior.
- `remove_dir_all` for setup cleanup and `retry` for delayed garbage-file cleanup.

## Integration Points
The file validates the boundaries between installer, installed rustup binary, proxy shim creation, self-replacement updater, release metadata, component/target initial installation, Windows registry entries, and rustup's normal update command. It also checks that old entrypoint names such as `rustup-setup` and browser-renamed `rustup-init(2)` continue to work.

## Risks
- Self-deletion and self-replacement are platform-sensitive, especially on Windows and macOS.
- Tests that invoke the installed binary rather than the harness binary can fail due to filesystem locking or delayed cleanup timing.
- Proxy setup must avoid overwriting unrelated user binaries, as shown by the rustfmt collision test.
- Release metadata parsing and download paths must remain compatible with self-update server layout.
- Installer defaults are user-visible and risky: changing stable-vs-requested defaults, profile behavior, or component flags can alter first-run experience.

## Test and Build Signals
Passing tests confirm that rustup can install itself, create and preserve proxies correctly, uninstall cleanly, update or skip updates according to policy, recover from updater leftovers, and honor installer flags. Failures usually indicate serious regressions in self-management, proxy installation, release-file handling, registry integration, or first-install defaults.
