# Research: sources/rustup/src/toolchain.rs

## Purpose

This file models an installed local toolchain and creates commands that run binaries from it. It handles existence checks, environment setup, rustc version probing, cargo and rust-analyzer fallback behavior, documentation paths, uninstalling, and listing installed components/targets.

## Important APIs/Data Structures

- `Toolchain<'a>` stores a `Cfg`, a `LocalToolchainName`, and the filesystem path to the toolchain.
- `from_local` opens an installed toolchain or installs a missing official toolchain when requested.
- `with_source` enriches missing-toolchain errors with context from `ActiveSource`.
- `new` and `exists` validate installed toolchain paths, including symlink-following directory opens.
- `binary_file`, `command`, and `create_command` resolve binaries and build `Command` instances.
- `set_env` and `set_ldpath` configure `CARGO_HOME`, `RUSTUP_TOOLCHAIN`, `RUSTUP_HOME`, loader path, recursion count, and `PATH`.
- `ensure_removed`, `installed_components`, and `installed_targets` expose local state operations.

## Control Flow

Opening a toolchain starts with `Cfg::toolchain_path`, then `Toolchain::exists` verifies that the directory can be opened through its parent. Command creation first handles special fallback cases: custom toolchains without cargo may borrow cargo from installed official `nightly`, `beta`, or `stable`; missing `rust-analyzer` may resolve to an external executable on `PATH` that is not the rustup proxy.

For ordinary commands, `create_command` appends the platform executable suffix when needed, prefers `<toolchain>/bin/<binary>` when present, otherwise falls back to PATH lookup until recursion limit is exceeded. On recursion exhaustion, official toolchains delegate to `DistributableToolchain::recursion_error`; custom toolchains produce a custom-toolchain-specific diagnostic.

## Dependencies

The file depends on `Cfg`, `ActiveSource`, `EnsureInstalled`, `DistOptions`, toolchain descriptor types, `InstallPrefix`, `Components`, `install`, `env_var`, `fs_at`, `same_file`, `url`, and `wait_timeout`. It re-exports name types and `DistributableToolchain` from sibling modules.

## Integration Points

CLI proxy execution uses `Toolchain::command` to run `rustc`, `cargo`, and other tools. Install/update commands convert official toolchains into `DistributableToolchain`. Documentation commands use `doc_path` and `open_docs`. Uninstall and component/target list commands use `ensure_removed`, `installed_components`, and `installed_targets`.

## Risks

`PATH` and loader path handling is platform-sensitive, especially Windows DLL search behavior and macOS fallback library paths. Cargo fallback intentionally runs cargo from another toolchain with the primary toolchain environment, so subtle environment changes can regress recursive cargo behavior. Recursion-count diagnostics depend on mapping binaries to components. Existence checks that follow symlinks must avoid accepting invalid dangling paths while still supporting linked toolchains.

## Test/Build Signals

Signals include proxy tests for `rustc --version`, cargo fallback tests, recursive cargo tests, `rust-analyzer` fallback behavior, uninstall tests, component/target list output, missing component diagnostics, and docs open path construction. Build failures would usually come from platform-specific imports or changed descriptor/config APIs.
