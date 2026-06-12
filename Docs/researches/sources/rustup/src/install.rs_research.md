# Research: sources/rustup/src/install.rs

## Purpose

This module implements installation and update of rustup toolchains, covering copied custom toolchains, symlinked custom toolchains, and distribution-managed toolchains.

## Important APIs and Data Structures

`UpdateStatus` reports `Installed`, `Updated(previous_version)`, or `Unchanged`. `InstallMethod<'cfg, 'a>` has `Copy`, `Link`, and `Dist(DistOptions)` variants. Its main API is async `install(manifest) -> Result<UpdateStatus>`. `uninstall(path)` removes an existing installation directory.

## Control Flow

`install` initializes a global rayon thread pool sized from `Process::io_thread_count`, logs whether this is an install or update, runs the selected method into the destination path, maps the boolean "changed" result to `UpdateStatus`, and verifies the resulting `Toolchain` exists. `run` removes pre-existing destinations for copy/link methods but not dist updates. Copy uses `utils::copy_dir`; link uses `utils::symlink_dir`; dist uses `InstallPrefix` and `DistOptions::install_into`, writing an update hash only when a new hash is returned.

## Dependencies

It depends on `Cfg`, dist options/manifests/install prefix, `RustupError`, toolchain name/types, filesystem utilities, rayon, `anyhow`, and tracing.

## Integration Points

`Cfg::ensure_installed` and dist update code construct `InstallMethod::Dist`. Custom toolchain add/link commands use copy/link variants. Final existence checks call back into `Toolchain::exists`.

## Risks

Global rayon initialization can fail if already initialized and is intentionally ignored. Copy/link methods remove existing destinations before replacing them, so errors after removal can leave no toolchain. Dist update path avoids pre-uninstall to support incremental updates. The final existence check is the last guard against incomplete installs.

## Test/Build Signals

No local tests are defined. Behavior is exercised through toolchain install/update, custom link/copy, and dist integration tests.
