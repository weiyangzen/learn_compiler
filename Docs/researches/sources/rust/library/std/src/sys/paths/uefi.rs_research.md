# Research: sources/rust/library/std/src/sys/paths/uefi.rs

## Purpose

This file implements UEFI environment path operations, including current directory, shell path list splitting/joining, current executable path, and directory changes through the UEFI shell.

## Important APIs/Data Structures

Important items are `PATHS_SEP`, `getcwd`, `chdir`, `SplitPaths`, `split_paths`, `JoinPathsError`, `join_paths`, `current_exe`, `temp_dir`, and `home_dir`.

## Control Flow

`getcwd` uses the UEFI shell's `get_cur_dir` when available, otherwise derives the directory from `current_exe`. `chdir` requires shell support and calls `set_cur_dir`. `SplitPaths` iterates wide strings separated by `;`, while `join_paths` rejects segments containing `;`. `current_exe` reads the loaded image device path protocol.

## Dependencies

The file depends on `r_efi` device path protocols, UEFI OS string extensions, PAL helpers, `unsupported_err`, and `PathBuf`.

## Integration Points

It is selected by `sys/paths/mod.rs` for UEFI. Process resolution and `env::current_dir`, `env::split_paths`, and `env::join_paths` use these functions.

## Risks

Several operations require the UEFI shell; without it, `chdir` is unsupported and `getcwd` falls back to executable location. `temp_dir` panics because UEFI has no dedicated temp directory.

## Test/Build Signals

Build signals are UEFI target compilation. Tests should cover shell-present and shell-absent current directory behavior, path-list splitting/joining, semicolon rejection, current executable device path lookup, and panic/None behavior for temp/home.
