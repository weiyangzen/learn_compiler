# Research: sources/rustup/src/cli/self_update/unix.rs

## Purpose

`unix.rs` provides Unix-specific implementation pieces for self-update and install/uninstall: anti-sudo checks, profile PATH edits, env file writing, self-replacement, and Cargo home removal.

## Important APIs and Data Structures

- `do_anti_sudo_check()` detects mismatches between `$HOME` and the effective user's passwd home.
- `delete_rustup_and_cargo_home()` removes Cargo home on uninstall.
- `do_add_to_path()` appends shell source commands to selected rc files.
- `do_remove_from_path()` removes shell source commands from rc files.
- `do_write_env_files()` writes each unique shell env script once.
- `run_update()` executes downloaded `rustup-init --self-replace`.
- `self_replace()` installs the running binary and proxies.
- `remove_legacy_paths()` cleans pre-1.23 style PATH/source lines.

## Control Flow

During install, the anti-sudo check can warn or fail depending on prompt mode. `do_write_env_files()` iterates available shells and writes unique env scripts. `do_add_to_path()` appends a shell-specific source command to each update rc file unless it already appears, creating parent directories when needed. During uninstall, `do_remove_from_path()` scans a broader rcfile set and rewrites files without exact matching source lines, then removes legacy PATH additions.

Self-update runs the downloaded setup binary with `--self-replace`; the replacement stage calls back into `install_bins()` to copy the current executable into Cargo bin and recreate proxies.

## Dependencies

The module depends on shell detection from `shell.rs`, parent `install_bins()`, `Process`, filesystem utilities, `Command`, and tracing warnings/errors.

## Integration Points

`self_update.rs` re-exports `run_update()` and `self_replace()` on Unix and calls the PATH/env helpers during install and uninstall. The profile mutation logic must remain consistent with source strings generated in `shell.rs`.

## Risks

Profile cleanup is whitespace-sensitive and rewrites whole files, so formatting drift can leave stale lines. Anti-sudo detection can block unusual but intentional installations unless `-y` or skip variables are used. Removing all of Cargo home during uninstall is broad and assumes rustup owns that tree. Self-replacement depends on executing the downloaded updater successfully.

## Test and Build Signals

Signals include Unix install/uninstall tests for rcfile additions and removals, sudo-home mismatch tests, legacy PATH cleanup tests, self-update replacement smoke tests, Cargo home deletion behavior, and cfg builds that ensure Unix-only code is isolated from Windows.
