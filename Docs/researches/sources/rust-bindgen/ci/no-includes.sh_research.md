# Research: sources/rust-bindgen/ci/no-includes.sh

## Purpose
This CI script prevents bindgen test headers from depending on system headers, preserving deterministic generated output across machines.

## Important APIs/data structures
The script uses Bash with `set -eu`, changes to the repository root, and runs `grep -rn '#include\s*<(?!stdarg).*>' bindgen-tests/tests/headers`.

## Control flow
It prints a status line, runs the grep, exits successfully if no forbidden include is found, and otherwise prints an explanatory failure message before exiting with status 1.

## Dependencies
It depends on Bash, `grep` with support for the used regular expression syntax, and the `bindgen-tests/tests/headers` directory layout.

## Integration points
This belongs in CI before or alongside generated binding checks. It allows `stdarg.h` because wrapped `va_list` support requires it and it has been available since C89.

## Risks
The negative lookahead regex may not be portable to all grep implementations unless CI uses a compatible one. A directory layout change would silently break coverage unless the script path is updated.

## Test/build signals
A passing run prints that no forbidden includes were found. A failing run identifies matching header files and blocks CI.
