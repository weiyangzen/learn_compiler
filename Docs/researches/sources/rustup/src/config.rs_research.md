# Research: sources/rustup/src/config.rs

## Purpose

`config.rs` is the central rustup configuration coordinator. It loads settings and fallback settings, resolves active toolchains from CLI/env/override files/defaults, controls auto-install behavior, mutates persistent settings, manages toolchain paths and update hashes, and bridges selected toolchains to installation/update logic.

## Important APIs and Data Structures

`Cfg<'a>` stores rustup directories, settings file, fallback settings, dist root URLs, current directory, process abstraction, override state, and auto-install policy. `ActiveSource` records why a toolchain is active. `EnsureInstalled<T>` pairs a toolchain-like value with `UpdateStatus`. `OverrideFile` and `ToolchainSection` model `rust-toolchain.toml`. `OverrideCfg` represents path-based, custom, or official overrides with optional components/targets/profile. `InstalledPath` describes paths associated with an installed toolchain.

## Control Flow

`Cfg::from_env` creates `RUSTUP_HOME`, reads settings, loads Unix fallback settings, derives directories, resolves `RUSTUP_TOOLCHAIN`, and computes dist roots. Active toolchain resolution checks command-line override, then environment override, then directory override database and `rust-toolchain{.toml}` files while walking ancestors, then default. `ensure_active_toolchain` installs official toolchains when needed and validates custom/path toolchains. `ensure_installed` checks non-host restrictions, builds `DistOptions`, installs missing distributable toolchains, or force-updates when requested components/targets are absent. Settings mutators write through `SettingsFile`.

## Dependencies

It depends on CLI common/self-update types, dist types, fallback settings, install methods, process abstraction, settings persistence, toolchain name/toolchain APIs, and utility filesystem helpers. It uses `serde`, `toml`, `anyhow`, `thiserror`, and tracing.

## Integration Points

Most rustup commands instantiate `Cfg` and use it to locate toolchains, settings, downloads, update hashes, and dist servers. Toolchain files and override DB entries are integrated here. Installer, proxy, component, target, and update code all depend on this configuration layer.

## Risks

Override precedence is subtle and user-visible. Relative path toolchains are intentionally rejected for security. Fully qualified toolchain names in portable toolchain files are only permitted if already installed. Auto-install must be disabled for commands that should not implicitly fetch toolchains. Directory reads in `list_toolchains` intentionally discard some per-entry errors.

## Test/Build Signals

Unit tests cover legacy and TOML toolchain-file parsing, empty/invalid files, path-only files, components/targets/profile fields, and syntax errors. Runtime behavior is heavily integration-tested through rustup command scenarios.
