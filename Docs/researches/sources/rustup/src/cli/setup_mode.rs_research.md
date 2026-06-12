# Research: sources/rustup/src/cli/setup_mode.rs

## Purpose

This file implements the `rustup-init` entry point. It parses installer-specific CLI flags, configures console logging, handles hidden internal commands, constructs installer options, creates a rustup configuration, and delegates actual installation to `self_update::install`.

## Important APIs and Data Structures

`RustupInit` is the clap parser for `rustup-init[EXE]`. It includes verbosity/quiet flags, prompt control, default host/toolchain selection, profile, requested components/targets, path modification opt-out, default-toolchain update opt-out, and hidden `--self-replace`/`--dump-testament` commands. The exported async `main(current_dir, process, console_filter)` returns `utils::ExitCode`.

## Control Flow

`main` uses `RustupInit::try_parse`. Help/version errors are rendered to the process stdout and return success; other parser errors become formatted errors. `--self-replace` immediately calls `self_update::self_replace`; `--dump-testament` calls `common::dump_testament`. Complete profile selection emits a warning. The console filter is updated from quiet/verbose flags, then an `InstallOpts` object is built from parsed options. Finally `Cfg::from_env` initializes runtime configuration and `self_update::install` performs the installation.

## Dependencies

It depends on `clap`, `tracing`, `tracing_subscriber::reload`, rustup CLI common helpers, `self_update::InstallOpts`, `Cfg`, `Profile`, `Process`, `MaybeOfficialToolchainName`, and `utils`.

## Integration Points

This is the setup-mode bridge between binary startup and installer logic. It feeds installation choices into `self_update`, while `Cfg::from_env` connects installer behavior to `RUSTUP_HOME`, settings, dist server configuration, and process abstraction.

## Risks

Hidden options are powerful and must stay inaccessible to normal users except when invoked by self-update/CI. Component and target vectors are converted to borrowed string slices, so the local vectors must outlive the `install` call. Console filter changes happen after hidden commands but before normal install.

## Test/Build Signals

No tests are defined in this file. Behavior is exercised by installer integration tests and clap parsing tests elsewhere. Build requires clap derive and async callers to await `main`.
