# Research: sources/meson/mesonbuild/scripts/itstool.py

## Purpose
Wraps `itstool` for joining translations into XML-like source files using compiled `.mo` files.

## Important APIs/Data Structures
The global parser supports a `join` command, build directory, input/output paths, custom itstool executable, ITS files, and positional MO files. `run_join()` implements the translation join operation.

## Control Flow
`run()` selects a build directory from `--build-dir`, `MESON_BUILD_ROOT`, or cwd, then dispatches `join`. `run_join()` creates a temporary directory under the build dir, validates each MO file, copies it to `<locale>.mo` based on path layout, builds the `itstool -j` command, and runs it.

## Dependencies
Uses external `itstool`, standard `tempfile`, `shlex`, and `shutil`.

## Integration Points
Used by Meson's i18n helpers where itstool must infer locales from MO filenames. The temporary rename step adapts Meson's generated MO paths to itstool expectations.

## Risks
Locale inference depends on `LC_MESSAGES` path conventions. Non-`.mo` files and missing MO files are hard failures. The custom `--itstool` string is shell-split, so quoting must be correct.

## Test/Build Signals
Successful `join` writes the requested output and returns the itstool exit code. Tests should cover locale extraction, ITS arguments, missing files, invalid suffixes, and explicit build dirs.
