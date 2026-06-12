# Research: sources/rust/library/std/src/env.rs

## Purpose

This file implements the public `std::env` module for inspecting and manipulating process environment state: current directory, environment variables, path-list parsing/joining, home/temp/current executable paths, process arguments, and target constants.

## Important APIs/Data Structures

- Directory APIs: `current_dir`, `set_current_dir`, `home_dir`, `temp_dir`, and `current_exe`.
- Environment variable APIs: `vars`, `vars_os`, `var`, `var_os`, unsafe `set_var`, and unsafe `remove_var`.
- Path-list APIs: `split_paths`, `join_paths`, `SplitPaths`, and `JoinPathsError`.
- Argument APIs: `args`, `args_os`, `Args`, and `ArgsOs`.
- Error types: `VarError::{NotPresent, NotUnicode}` and `JoinPathsError`.
- `consts` module exposes target constants such as `ARCH`, `FAMILY`, `OS`, `DLL_PREFIX`, `DLL_SUFFIX`, `DLL_EXTENSION`, `EXE_SUFFIX`, and `EXE_EXTENSION`.

## Control Flow

Most public functions delegate to platform backends. `current_dir`, `set_current_dir`, `home_dir`, `temp_dir`, and `current_exe` call `paths_imp`. `vars_os` and `var_os` call `env_imp`; `vars` and `var` wrap OS strings and convert to Unicode, panicking during iterator conversion or returning `VarError::NotUnicode` for single lookup. `set_var` and `remove_var` call unsafe platform mutation functions and panic with contextual messages on backend errors. `split_paths` wraps a platform iterator; `join_paths` maps backend errors into `JoinPathsError`. `args` wraps `args_os` and converts each argument to `String`; `ArgsOs` delegates optimized iterator methods to `sys::args::Args`.

## Dependencies

The file depends on `crate::sys::{env as env_imp, paths as paths_imp}`, `crate::sys::args`, `crate::sys::env_consts::os`, `OsStr`, `OsString`, `Path`, `PathBuf`, `io`, `fmt`, `Error`, `NonZero`, `Try`, and `array::IntoIter`.

## Integration Points

`std::env` is a stable facade over platform-specific `sys` modules. It integrates with `std::process::Command` by documenting child-process environment alternatives, with path handling through `Path`/`PathBuf`, with FFI/platform strings through `OsStr`/`OsString`, and with target configuration through compile-time environment and `sys::env_consts`.

## Risks

- `set_var` and `remove_var` are unsafe because environment mutation can race with readers on many non-Windows platforms.
- Unicode wrappers intentionally panic on invalid Unicode in `vars` and `args`; callers needing lossless data must use `_os` variants.
- `current_exe` is documented as security-sensitive because returned paths can be attacker influenced on some platforms.
- `temp_dir` can point to shared or symlinked locations; fixed names there are insecure.
- `split_paths`/`join_paths` are platform-specific and can panic or error on targets without PATH-like semantics.
- `Args` and `ArgsOs` are explicitly `!Send` and `!Sync`.

## Test/Build Signals

The file has no local `#[test]` functions. Build signals are stable API attributes, platform backend resolution, iterator trait implementations, negative impls for send/sync, and doctests in examples. Runtime correctness depends heavily on platform-specific `sys` tests outside this file.
