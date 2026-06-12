# Research: sources/rust/src/tools/opt-dist/src/utils/io.rs

## Purpose
This module centralizes filesystem helpers used by `opt-dist` for directory reset/copy/move/delete, archive unpacking, file enumeration, and unique artifact lookup.

## Important APIs/Data Structures
Public helpers include `reset_directory`, `copy_directory`, `copy_file`, `move_directory`, `count_files`, `delete_directory`, `unpack_archive`, `get_files_from_dir`, and `find_file_in_dir`. Paths use `camino::Utf8Path`/`Utf8PathBuf` where possible.

## Control Flow
Operations log their action, call standard filesystem APIs or `fs_extra`, and return `anyhow::Result`. `unpack_archive` asserts `.tar.xz`, opens the file, decodes xz, and unpacks a tar archive. `find_file_in_dir` glob-matches a prefix/suffix and requires exactly one result.

## Dependencies
It depends on `anyhow`, `camino`, `fs_extra`, `glob`, `tar`, and `xz`.

## Integration Points
The helpers are used by `main.rs` for artifact resets and rustc-perf copying, `tests.rs` for dist archive unpacking, and `training.rs` for profile cleanup/counting.

## Risks
`reset_directory` ignores deletion errors before recreating the directory. `find_file_in_dir` fails when multiple matching artifacts exist, so stale dist files can break later stages. UTF-8 path conversion unwraps and assumes paths are representable.

## Test/Build Signals
There are no direct tests. Build/runtime signals are log lines such as `Copying directory`, `Deleting directory`, and explicit errors for missing or duplicate matched files.
