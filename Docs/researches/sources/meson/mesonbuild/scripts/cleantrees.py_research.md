# Research: sources/meson/mesonbuild/scripts/cleantrees.py

## Purpose

This file implements a Meson cleaner helper for deleting selected generated directory trees inside a build directory. It is intended to be invoked by Meson-generated cleanup commands, not directly by users.

## Important APIs/Data Structures

- `rmtrees(build_dir, trees)` removes relative directory paths under `build_dir`.
- `run(args)` expects exactly one pickle data file containing `build_dir` and `trees` attributes.
- The script uses `path_has_root()` to reject absolute paths before deletion.

## Control Flow

`run()` validates it received a single data-file argument, unpickles the data, and passes its build directory and tree list to `rmtrees()`. `rmtrees()` iterates each tree, skips absolute/rooted paths with a message, joins relative paths to the build directory, and removes only existing directories with `shutil.rmtree(ignore_errors=True)`. Cleanup always returns `0` after processing valid input.

## Dependencies

The file depends on `os`, `sys`, `shutil`, `pickle`, typing, and `mesonbuild.utils.platform.path_has_root`.

## Integration Points

Backends serialize clean-tree metadata and invoke this script during generated clean operations. The serialized data shape likely corresponds to backend clean-tree objects containing `build_dir` and `trees`.

## Risks

- It unpickles the input file, so the file must be trusted Meson-generated data.
- Deletion ignores errors, which avoids failing cleanup but can hide permission or race failures.
- Safety depends on `path_has_root()` and joining paths under `build_dir`; paths containing `..` are not explicitly rejected in this file.
- It removes entire directories recursively.

## Test/Build Signals

Useful signals include cleaning relative generated directories, skipping absolute paths, handling missing paths and files, preserving directories outside the build directory, malformed argument count returning `1`, and integration tests for backend clean targets that generate this script invocation.
