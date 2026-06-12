# Research: sources/rustup/src/settings.rs

## Purpose

This module owns rustup's persistent `settings.toml` format, including lazy loading, cached mutation, serialization, metadata versioning, default host/toolchain/profile settings, overrides, PGP keys, and auto-update/install settings.

## Important APIs and Data Structures

`SettingsFile` stores the path and an in-memory `RefCell<Option<Settings>>`. It exposes `with` and `with_mut` to read or mutate settings, writing changes after mutation. `Settings` is the TOML-serialized structure. `MetadataVersion` supports `V2` and default `V12`, implements `FromStr` and `Display`.

## Control Flow

`SettingsFile::read_settings` lazily populates the cache. If the settings file exists, it reads and parses TOML; otherwise it creates a default settings file. `with` ensures settings are loaded and passes an immutable reference to a closure. `with_mut` loads, passes a mutable reference, then writes the serialized settings. Override operations convert paths to keys by canonicalizing existing paths and using display strings for missing paths.

## Dependencies

It depends on `serde`, `toml`, `anyhow`, `tracing::info`, CLI `SelfUpdateMode`, dist `AutoInstallMode` and `Profile`, `RustupError`, and `utils` file/path helpers.

## Integration Points

`Cfg` uses `SettingsFile` for all persistent configuration reads and writes. Directory override commands mutate `Settings::overrides`; toolchain selection reads defaults, profile, auto-install, and auto-self-update values.

## Risks

`write_settings` unwraps the cached settings, relying on callers to load first. `RefCell` borrow discipline is runtime-checked. Path keys differ depending on whether paths exist, which can affect override lookup consistency. Serialization output is user-visible and test-sensitive.

## Test/Build Signals

Unit tests cover default serialization/deserialization, basic settings with default toolchain/profile, and backward-compatible `default_host_triple` alias parsing.
