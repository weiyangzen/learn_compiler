# Research: sources/uclibc-ng/extra/scripts/relative_path.sh

## Purpose
This script computes a relative path from directory `$1` to directory `$2`.

## Important APIs/Data Structures
It canonicalizes `from` and `target` using `cd` plus `${PWD_CMD-pwd}`, strips duplicate and trailing slashes with `sed`, handles prefix cases specially, and otherwise computes a common prefix and `../` sequence.

## Control Flow
The script resolves both inputs, converts relative inputs to absolute paths, checks whether target is below from, checks whether from is below target, then falls back to common-prefix removal and relative path construction.

## Dependencies
It depends on POSIX shell, `cd`, `pwd or PWD_CMD`, `and sed`.

## Integration Points
It can support build/install logic that needs relative symlink or include paths without relying on nonportable `realpath --relative-to`.

## Risks
The comments note assumptions that inputs do not contain `.` or `..` components unless filesystem canonicalization handles them. Paths with sed-special characters are not escaped beyond normal slash handling.

## Test/Build Signals
Known checks include same-directory output, target-under-source output without leading `./`, and sibling-directory output containing the expected number of `../` components.
