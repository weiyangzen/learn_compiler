# Research: sources/valgrind/vg-in-place

## Purpose
This shell wrapper runs an in-place Valgrind build without installing it by setting library lookup paths to the local `.in_place` directory.

## Important APIs/Data Structures
Key variables are `dollarzero`, `scriptname`, and `vgbasedir`. It sets `VALGRIND_LIB` and `VALGRIND_LIB_INNER` for the executed process.

## Control Flow
It resolves `$0`, follows one symlink if necessary, converts relative invocation to an absolute path using `$PWD`, derives the base directory, then `exec`s `coregrind/valgrind` with the original arguments and in-place library environment.

## Dependencies
Depends on POSIX shell, `readlink`, `dirname`, and a built `coregrind/valgrind` plus `.in_place` tree under the same base directory.

## Integration Points
Used by developers and tests to run the just-built Valgrind tree before installation, including inner builds that consult `VALGRIND_LIB_INNER`.

## Risks
Only one symlink level is resolved. Relative symlink targets are interpreted from the current directory rather than necessarily the symlink directory. Missing build artifacts cause `exec` failure.

## Test/Build Signals
Successful signal is that invoking this wrapper runs the local Valgrind binary and loads local preload/tool files.
