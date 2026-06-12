# Research: sources/rustup/src/cli/self_update.rs

## Purpose

`self_update.rs` implements rustup installation, self-update, self-uninstall, proxy installation, installer prompts, self-update policy, and release-version discovery. It is the central lifecycle module for installing the single rustup binary and managing its hardlinked or symlinked proxies.

## Important APIs and Data Structures

- `InstallOpts` carries installer choices: default host, default toolchain, profile, PATH behavior, update behavior, components, and targets.
- `SelfUpdateMode` supports `enable`, `disable`, and `check-only`.
- `SelfUpdatePermission` distinguishes hard failure, skip on Unix, and permit.
- Major public functions include `install()`, `uninstall()`, `update()`, `prepare_update()`, `check_rustup_update()`, `cleanup_self_updater()`, `install_proxies()`, and platform re-exports such as `run_update()` and `self_replace()`.
- Internal helpers cover prompt text, existing Rust detection, proxy sanity checks, version parsing, release TOML parsing, and installer binary placement.

## Control Flow

Installation validates the requested host/toolchain, checks for existing Rust or settings, optionally performs Unix anti-sudo checks, shows interactive Markdown prompts, installs the rustup binary into `CARGO_HOME/bin`, writes Unix env files, modifies PATH unless disabled, ensures `RUSTUP_HOME`, installs or updates the selected default toolchain, sanity-checks proxies, sets the default, and prints post-install guidance.

Self-update checks policy and permissions, downloads the current release's `rustup-init` into `CARGO_HOME/bin`, marks it executable, and delegates replacement to platform-specific `run_update()`. Uninstall removes `RUSTUP_HOME`, optionally edits PATH, deletes most of `CARGO_HOME`, and delegates final rustup binary cleanup to platform-specific code.

## Dependencies

The module depends on clap value enums, serde, toml parsing, tempfile, same-file handles, tracing, shell/unix or windows platform modules, common CLI helpers, markdown rendering, config, distribution/download/install types, process utilities, toolchain types, and proxy tool lists.

## Integration Points

`rustup_mode.rs` calls it for `rustup self`, update policy, and setup-related operations. `proxy_mode.rs` and `rustup_mode.rs` call `cleanup_self_updater()`. Unix submodules provide PATH and replacement mechanics; Windows submodules provide equivalent registry and self-delete behavior.

## Risks

This module mutates user homes, profile files, toolchain directories, and rustup's own executable, so partial failures can leave inconsistent state. Proxy installation must avoid clobbering unrelated preexisting tools while still repairing missing proxies. Release metadata and installer downloads are network-dependent. Self-update is disabled under some CI and feature configurations, and permission detection differs by platform.

## Test and Build Signals

Signals include installer UI tests, default-toolchain unit tests in this file, `install_bins_creates_cargo_home`, self-update and self-uninstall suites, proxy sanity checks for `cargo` and `rustc`, no-self-update feature builds, Unix and Windows cfg builds, and release manifest parse/download tests.
