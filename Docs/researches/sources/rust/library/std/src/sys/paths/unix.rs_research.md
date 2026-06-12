# Research: sources/rust/library/std/src/sys/paths/unix.rs

## Purpose

This file implements Unix-family `std::env` path operations: current directory, directory changes, PATH splitting/joining, current executable lookup, temporary directory, and home directory.

## Important APIs/Data Structures

Important APIs include `getcwd`, `chdir`, `SplitPaths`, `split_paths`, `JoinPathsError`, `join_paths`, target-specific `current_exe`, `temp_dir`, and `home_dir`.

## Control Flow

`getcwd` grows a buffer until libc succeeds, except ESP-IDF returns `/`. `chdir` calls libc except on unsupported ESP-IDF. PATH splitting maps colon-separated byte slices to `PathBuf`; joining rejects segments containing `:`. `current_exe` is selected per target through procfs, sysctl, platform APIs, argv/PATH inference, or unsupported stubs. `home_dir` prefers `$HOME` and may fall back to `getpwuid_r`.

## Dependencies

The file depends on libc, Unix OS string byte extensions, `run_path_with_cstr`, `cvt`, filesystem metadata/readlink APIs, environment variables, and many target cfgs.

## Integration Points

`sys/paths/mod.rs` selects this module for `target_family = "unix"`. It backs `std::env` APIs and process executable discovery for Unix-like targets.

## Risks

`current_exe` is highly platform-specific and often depends on procfs, sysctl, or argv conventions. `join_paths` rejects literal separators. Home fallback buffer sizing and passwd access must be safe across libc variants.

## Test/Build Signals

Tests should cover `getcwd` buffer growth, `chdir`, PATH split/join, separator rejection, temp dir env override, home dir env and fallback behavior, and each target-specific `current_exe` branch in platform CI.
