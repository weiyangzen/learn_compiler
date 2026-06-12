# Research: sources/meson/mesonbuild/scripts/delwithsuffix.py

## Purpose
Deletes all files under a supplied directory whose names end with a supplied suffix. It is a small internal cleanup helper.

## Important APIs/Data Structures
The only public entry point is `run(args) -> int`. It expects exactly two arguments: a root directory and suffix. The suffix is normalized to include a leading dot.

## Control Flow
Argument validation prints usage and exits on the wrong arity. The script walks the tree with `os.walk`, checks each file name with `str.endswith`, and removes matching files with `os.unlink`.

## Dependencies
Only Python standard-library `os`, `sys`, and typing are used.

## Integration Points
Suitable for Meson-generated custom cleanup commands where build artifacts with a known suffix must be removed recursively.

## Risks
There is no dry-run mode, confirmation, symlink-specific handling, or error recovery. A broad suffix and root can delete many files. Permission errors propagate.

## Test/Build Signals
Successful execution returns `0` and produces no output. Tests should use a temporary tree with matching and non-matching suffixes and verify only expected files were removed.
