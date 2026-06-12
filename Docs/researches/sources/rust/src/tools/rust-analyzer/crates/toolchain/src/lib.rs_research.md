# Research: sources/rust/src/tools/rust-analyzer/crates/toolchain/src/lib.rs

## Purpose
This library centralizes discovery of Rust toolchain executables and construction of commands that should not trigger rustup auto-installation. It supports `cargo`, `rustc`, `rustup`, and `rustfmt` lookups from environment variables, `PATH`, and Cargo home.

## Important APIs/Data Structures
`Tool` enumerates supported tools and provides `name`, `path`, `prefer_proxy`, `proxy`, and `path_in`. `NO_RUSTUP_AUTO_INSTALL_ENV` is the environment pair `("RUSTUP_AUTO_INSTALL", "0")`. `command` wraps `std::process::Command` creation, sets the working directory, disables rustup auto-install, and applies extra environment overrides. Private helpers include `lookup_as_env_var`, `lookup_in_path`, `cargo_proxy`, `get_cargo_home`, `invoke`, and public `probe_for_binary`.

## Control Flow
Executable discovery runs through ordered probe lists. `prefer_proxy` checks Cargo-home proxy first, then environment variable, then `PATH`, and finally falls back to the bare executable name. `path` prioritizes the explicit environment variable, then `PATH`, then Cargo-home proxy, then bare name. `probe_for_binary` checks the provided path and, on platforms with an executable suffix, the same path with `env::consts::EXE_EXTENSION`. `command` iterates over the extra environment map, setting keys for `Some` values and removing keys for `None`.

## Dependencies
The crate uses `camino::{Utf8Path, Utf8PathBuf}` for UTF-8 paths, `home::home_dir` for default Cargo home, standard environment and path APIs, and `std::process::Command`.

## Integration Points
This is used anywhere rust-analyzer invokes Cargo, rustc, rustup, or rustfmt. The distinction between `path` and `prefer_proxy` matters for rustup-managed tools: some call sites want explicit env/PATH resolution first, while others prefer the Cargo-home proxy. `command` is an integration guard against unexpected rustup downloads during analysis.

## Risks
Only UTF-8 paths are returned, so non-UTF-8 environment paths or home directories are ignored. `is_file` checks existence but not execute permissions. Environment variables are accepted as direct paths without probing. The documented probe order comments need to stay aligned with the actual arrays passed to `invoke`.

## Test/Build Signals
Compilation under `cargo check -p toolchain` verifies the API and platform cfgs. Behavioral tests should cover env-var precedence, PATH lookup, Cargo-home lookup, Windows executable extension handling, non-UTF-8 rejection, and `command` environment removal.
