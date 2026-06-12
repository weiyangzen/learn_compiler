# Research: sources/rust/src/tools/tidy/src/bins.rs

## Purpose

This tidy check prevents accidental checked-in executable binaries, mainly on Unix filesystems where executable bits are meaningful.

## Important APIs and Data Structures

Important APIs are platform-specific `check_filesystem_support` and `check`, Unix helpers `is_executable`, `filter_rust_installer_no_so_bins`, the `FilesystemSupport` enum, `RI_EXCLUSION_LIST`, and allowed executable paths `configure` and `x`.

## Control Flow

On Unix, tidy first can verify filesystem support by creating a temporary file and checking whether it is executable by default. The check walks files without reading contents, skips directories and known exclusions, ignores script/font extensions, checks executable bits, and asks `git ls-files` whether the executable is tracked before reporting an error.

## Dependencies

Dependencies are Unix metadata extensions, filesystem IO, `git ls-files`, `crate::walk`, and tidy diagnostics. On Windows the exported functions are no-ops because all files may appear executable.

## Integration Points

It integrates with repository-level tidy runs and protects Git history from large accidental test binaries while allowing known rust-installer fixture binaries.

## Risks

Risks include false positives or skipped checks on filesystems that mishandle executable bits, stale rust-installer exclusions, and shelling out to git for every executable candidate. Script extension allowlists must stay intentional.

## Test and Build Signals

Signals are tidy runs on Unix, filesystem support probing, and diagnostics such as `binary checked into source`. Windows builds only validate that the no-op implementation compiles.
