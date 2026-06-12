# Research: sources/rustup/src/utils/raw.rs

## Purpose

This file contains low-level filesystem and platform helpers used by the higher-level `utils` facade. It deliberately returns `io::Result` and avoids rustup-specific error wrapping so callers can decide how to contextualize failures.

## Important APIs/Data Structures

- Directory and file predicates: `ensure_dir_exists`, `is_directory`, `is_file`, `path_exists`, and `open_dir_following_links`.
- File mutation helpers: `write_file`, `append_file`, and `filter_file`.
- Link and directory helpers: `symlink_dir`, Windows `symlink_junction_inner`, `remove_dir`, `copy_dir`, and `copy_symlink`.
- Command lookup helpers on non-Windows: `find_cmd` and private `has_cmd`.
- Windows submodule `windows::to_u16s` converts paths to NUL-terminated UTF-16 for WinAPI calls.
- `random_string` generates lowercase/digit/underscore identifiers.

## Control Flow

`ensure_dir_exists` checks metadata and creates missing directories after invoking a callback. `write_file` and `append_file` write data then call `sync_data` for durability. `filter_file` streams lines from source to destination, writing only lines accepted by the predicate and returning the removal count.

`symlink_dir` removes an existing destination and creates a platform symlink; on Windows it falls back to a junction. `remove_dir` removes symlinks as links, otherwise retries recursive removal for transient directory errors and best-effort syncs the parent directory after success. `copy_dir` recursively preserves symlinks rather than following them.

## Dependencies

The module uses `rand` for random strings, `retry` for removal retries, `remove_dir_all` for robust recursive deletion, rustup `Process` for PATH lookup on non-Windows, and `windows_sys` APIs for junction creation and directory handles on Windows.

## Integration Points

`utils/mod.rs` wraps these helpers with `anyhow` and `RustupError` context. Toolchain existence checks use `open_dir_following_links`. Installer and test code rely on raw write/append/copy/remove behavior when precise `io::Error` handling is needed.

## Risks

Windows junction creation uses low-level unsafe API calls and assumes canonicalized path forms. Recursive deletion and parent-directory syncing are race mitigations but not guarantees under heavy parallel filesystem activity. `path_exists` follows metadata semantics, so permission errors look like nonexistence. `filter_file` uses line-based UTF-8-ish string handling through `BufRead::lines`, so it is not appropriate for arbitrary binary files.

## Test/Build Signals

There are no local unit tests here, but many higher-level tests exercise these helpers indirectly through install, uninstall, tempdir cleanup, proxy creation, and path lookup. Platform CI is the main signal for Windows junction and Unix symlink behavior.
