# Research: sources/rust/src/tools/run-make-support/src/fs.rs

## Purpose
This module provides panic-on-failure filesystem helpers with contextual errors and cross-platform symlink handling for run-make tests.

## Important APIs/Data Structures
Public helpers cover symlink copy/creation, recursive directory copying/removal, file/directory read/write/copy/remove/create/rename, metadata, permissions, shallow listing, and directory-entry callbacks.

## Control Flow
Most wrappers call a std filesystem API and panic with the path on error. `copy_dir_all` recursively copies directories while preserving symlinks as symlinks. `copy_symlink_raw` reads the original symlink target and creates an equivalent link using Unix or Windows APIs.

## Dependencies
It depends on std filesystem/path/io APIs and `build_helper::fs::recursive_remove` for robust recursive deletion.

## Integration Points
`lib.rs` exposes this module as `rfs`. Assertion and diff modules use it internally. Tests use these wrappers for clearer diagnostics than raw std fs calls.

## Risks
Panic-on-error is test-oriented. Symlink behavior varies by platform and permissions, especially on Windows. Recursive copy does not handle all special filesystem entities.

## Test/Build Signals
No direct tests in this file. Downstream tests validate helpers through successful file setup/cleanup and clearer failures when filesystem operations break.
