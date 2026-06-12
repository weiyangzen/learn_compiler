# Research: sources/rustup/src/cli/self_update/windows.rs

## Purpose

This Windows-only self-update and installation support module handles rustup-init MSVC prerequisite guidance, optional Visual Studio bootstrap installation, Windows PATH registry edits, Add/Remove Programs registration, self-replacement, and the special Windows uninstall flow needed because running executables cannot be deleted while open.

## Important APIs and Data Structures

Key public/internal APIs are `maybe_install_msvc`, `do_msvc_check`, `try_install_msvc`, `do_add_to_path`, `do_remove_from_path`, `run_update`, `self_replace`, `complete_windows_uninstall`, and `delete_rustup_and_cargo_home`. `VsInstallPlan` distinguishes automatic versus manual prerequisite installation. `ContinueInstall` tells the caller whether rustup installation should continue after Visual Studio setup. `VsInstallError` maps Visual Studio bootstrapper exit codes to user-facing messages. Test-only `RegistryGuard`, `RegistryValueId`, and `USER_PATH` isolate registry mutations.

## Control Flow

Installation checks call `do_msvc_check` to decide whether the selected host tuple targets MSVC and lacks `cl.exe`. `maybe_install_msvc` then either warns, prompts for automatic/manual install, or shows manual guidance. Automatic install downloads `vs_community.exe`, runs it with C++ tools and optionally Windows SDK components, then interprets exit status and rechecks prerequisites.

PATH mutation reads `HKCU\Environment\PATH`, computes a new value with `_add_to_path` or `_remove_from_path`, writes `REG_EXPAND_SZ`, and broadcasts `WM_SETTINGCHANGE`. Uninstall copies `rustup.exe` to a temporary gc executable, opens it with delete-on-close semantics, spawns it, and the gc process waits for the parent before deleting `CARGO_HOME`.

## Dependencies

The module depends on Windows registry APIs, `windows_sys`, `windows_result`, `cc::windows_registry`, `reqwest`-backed `DownloadOptions`, rustup CLI helpers, `Cfg`, `Process`, `TargetTuple`, and `utils` filesystem/process helpers.

## Integration Points

It is called by Windows installer/self-update paths in `cli::self_update`. It updates global user environment state, Add/Remove Programs metadata, and invokes shared binary installation through `install_bins`.

## Risks

Registry PATH matching uses substring windows, so boundary handling is critical around semicolons and non-Unicode data. The parent-process wait admits a PID reuse race. Visual Studio bootstrapper behavior can be ambiguous, requiring rechecks after failure. The uninstall gc flow relies on fragile Windows handle inheritance and timing.

## Test/Build Signals

Unit tests cover duplicate PATH insertion, non-Unicode PATH values, `REG_EXPAND_SZ` type, deleting empty PATH values, ignoring non-string PATH values, treating missing PATH as empty, and semicolon cleanup. Build is Windows-gated and depends on Windows SDK/registry crates.
