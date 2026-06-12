# Research: sources/rustup/src/utils/mod.rs

## Purpose

This file is rustup's higher-level utility facade. It wraps raw filesystem and process helpers with rustup-specific error context, retry behavior, logging, platform-sensitive link/copy semantics, executable permission handling, URL/path helpers, and exit-code composition.

## Important APIs/Data Structures

- `ExitCode` wraps process exit codes and defines `SUCCESS`, `FAILURE`, and `UPDATES_AVAILABLE`; `BitAnd`/`BitAndAssign` preserve the first non-success code.
- File and directory helpers include `ensure_dir_exists`, `read_file`, `write_file`, `append_file`, `filter_file`, `read_dir`, `buffered`, `file_size`, `remove_dir`, `remove_file`, and `ensure_file_removed`.
- Link/copy helpers include `symlink_dir`, `symlink_or_hardlink_file`, `hardlink_file`, `copy_dir`, `copy_file`, and `copy_file_symlink_to_source`.
- Path/process helpers include `canonicalize_path`, `parse_url`, `assert_is_file`, `assert_is_directory`, `open_browser`, `make_executable`, `current_exe`, `format_path_for_display`, `rename`, and `delete_dir_contents_following_links`.
- Unix-only `home_dir_from_passwd` resolves the effective user's home through libc.

## Control Flow

Most public functions call `raw` helpers or standard library operations, then add `RustupError` context through `anyhow::Context`. Removal and rename operations use Fibonacci retry with jitter for transient permission or in-use errors. `rename` also supports Linux cross-device copy-and-delete fallback when `permit_copy_rename` is true.

Copying distinguishes ordinary files from symlinks. `copy_file` preserves a symlink's original target, while `copy_file_symlink_to_source` creates a symlink pointing to the source path itself for self-update scenarios. `symlink_or_hardlink_file` first tries a relative symlink when possible, then falls back to a hard link except for macOS symlink edge cases.

## Dependencies

The module depends on `raw`, `notify`, and `units` submodules, `anyhow`, `retry`, `remove_dir_all`, `opener`, `url`, `tracing`, rustup `RustupError`, and libc on Unix. It re-exports selected raw predicates and command lookup helpers.

## Integration Points

Installer, updater, toolchain, distribution, and CLI code use this module for nearly all filesystem mutation. `Toolchain` uses `is_file`, `open_browser`, `canonicalize_path`, and removal helpers. Test harnesses use `write_file` and raw helpers through this facade.

## Risks

Filesystem behavior is platform-sensitive and often race-prone. Retry settings affect user-perceived latency and flakiness. Symlink preservation choices differ between install and self-update paths. `canonicalize_path` warns and returns the original path on failure, so callers must not assume canonical output. Linux copy-and-delete fallback changes atomicity when cross-device rename is permitted.

## Test/Build Signals

Embedded tests cover `remove_file` and `ensure_file_removed`. Broader signals come from install/uninstall/self-update tests, symlink and proxy creation behavior, cross-device rename environments, docs opening errors, and platform CI failures around permissions or path formatting.
