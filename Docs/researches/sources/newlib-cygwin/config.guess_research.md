# Research: sources/newlib-cygwin/config.guess

## Purpose
`config.guess` detects the current build machine and prints a GNU canonical system name. It is the build-side counterpart to `config.sub`, used by Autoconf when users do not explicitly pass `--build`.

## Important APIs/data structures
The command-line API supports `--help`, `--time-stamp`, and `--version`; otherwise it prints one triplet or quadruplet. Core variables are `UNAME_MACHINE`, `UNAME_RELEASE`, `UNAME_SYSTEM`, `UNAME_VERSION`, `LIBC`, `CC_FOR_BUILD`, `HOST_CC`, and temporary-file paths created by `set_cc_for_build`.

## Control flow
The script parses options, collects `uname` data, optionally compiles/preprocesses tiny probes, then runs a large ordered `case` table over `machine:system:release:version`. Branches specialize operating systems, CPU aliases, libc variants, object formats, and vendor defaults before echoing the detected canonical name.

## Dependencies
It depends on portable `/bin/sh`, `uname`, `sed`, `grep`, `mktemp` or fallback temporary directory creation, and sometimes a build compiler. Linux libc detection may use `<features.h>` preprocessing and `ldd --version`.

## Integration points
Top-level and subdirectory `configure` scripts call this file through Autoconf canonicalization macros. Its output flows into build/host/target variables used by `Makefile.tpl` and `config/acx.m4`.

## Risks
Because detection is heuristic and date-stamped, newer kernels, CPUs, or libc variants may be misidentified until the helper is refreshed. Compiler-assisted probes create temporary files and can fail in restricted environments.

## Test/build signals
`./config.guess` should emit one canonical name and exit 0. `--time-stamp` reports `2021-01-25`; stale timestamps can explain missing support for newer platforms.
