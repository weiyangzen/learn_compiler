# Research: sources/rustup/src/fallback_settings.rs

## Purpose

This module loads centralized fallback rustup settings on Unix systems, allowing distributors or administrators to provide initial/default configuration such as a default toolchain when a user settings file is absent or incomplete.

## Important APIs and Data Structures

`FallbackSettings` is a deserializable struct with `default_toolchain: Option<String>`. On Unix, `FallbackSettings::new(path)` returns `Result<Option<Self>>`, where `None` means no usable fallback file is available for conservative ignored cases.

## Control Flow

`new` reads the file via `utils::read_file`. If the read fails with `NotFound` or `PermissionDenied`, it returns `Ok(None)` because users may not be able to fix centralized files and logging is not initialized early enough for detailed diagnostics. Other IO or non-IO errors are propagated. Successful reads are parsed as TOML and wrapped with "error parsing settings" context.

## Dependencies

It depends on `serde::Deserialize`, `anyhow::Context`, Unix-only `std::io` and `Path`, and rustup `utils::read_file`.

## Integration Points

`Cfg::from_env` loads this module on Unix from `/etc/rustup/settings.toml` or `RUSTUP_OVERRIDE_UNIX_FALLBACK_SETTINGS`. `Cfg::get_default` consults fallback settings when user settings do not specify a default or cannot be read.

## Risks

Only a narrow set of read errors are ignored; malformed TOML still fails configuration. Fallback behavior is Unix-only, so Windows has no central fallback. Suppressing permission errors may make administrator misconfiguration less visible to users.

## Test/Build Signals

There are no local tests. Build behavior is gated by `#[cfg(unix)]`; non-Unix builds only compile the data type and skip the loader.
