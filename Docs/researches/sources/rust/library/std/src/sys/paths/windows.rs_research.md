# Research: sources/rust/library/std/src/sys/paths/windows.rs

## Purpose

This file implements Windows `std::env` path operations: PATH splitting/joining, current executable, current directory, directory changes, temporary directory, and home directory.

## Important APIs/Data Structures

Important items are `SplitPaths`, `split_paths`, `JoinPathsError`, `join_paths`, `current_exe`, `getcwd`, `chdir`, `temp_dir`, private `home_dir_crt`, and public `home_dir`.

## Control Flow

`SplitPaths` iterates wide characters, treating semicolons as separators except inside double quotes. `join_paths` quotes segments containing semicolons and rejects segments containing quotes. Path queries use `fill_utf16_buf` around `GetModuleFileNameW`, `GetCurrentDirectoryW`, and `GetTempPath2W`. `home_dir` prefers `USERPROFILE` and falls back to `GetUserProfileDirectoryW` variants.

## Dependencies

The file depends on Windows OS string wide encoding, Windows PAL `c`, `api`, `cvt`, `fill_utf16_buf`, `os2path`, raw handles on win7, and UWP/win7 cfg branches.

## Integration Points

`sys/paths/mod.rs` selects this module for Windows. It backs `std::env::split_paths`, `join_paths`, `current_exe`, `current_dir`, `set_current_dir`, `temp_dir`, and `home_dir`.

## Risks

The Windows PATH quote grammar is based on observed behavior, not a strict reference. Home directory lookup has different token behavior across UWP, win7, and newer Windows. `temp_dir` unwraps the OS call.

## Test/Build Signals

Tests should cover quoted semicolon path splitting, join quote rejection, current directory round trips, executable path retrieval, temp path retrieval, and home dir fallback across Windows target variants.
