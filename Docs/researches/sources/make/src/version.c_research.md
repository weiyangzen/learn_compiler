# Research: sources/make/src/version.c

## Purpose

`version.c` provides two global strings recording the GNU Make package version and configured build host. These values feed user-visible version output and automatic variables.

## Important APIs and Data Structures

- `const char *version_string = PACKAGE_VERSION;`
- `const char *make_host = MAKE_HOST;`
- A fallback defines `MAKE_HOST` as `"unknown"` if the build configuration did not provide it.

## Control Flow

There is no runtime control flow beyond static initialization. The compiler pulls `PACKAGE_VERSION` and optionally `MAKE_HOST` from `<config.h>`, then exposes the constants to the rest of the program.

## Dependencies

The file intentionally includes `<config.h>` rather than `"config.h"` so include search order prefers the build directory. It depends on `PACKAGE_VERSION` being configured by the build system.

## Integration Points

`define_automatic_variables()` in `variable.c` uses `version_string` for `MAKE_VERSION` and `make_host` for `MAKE_HOST`. Main/version reporting paths also depend on these globals.

## Risks

Incorrect include ordering can report source-tree configuration instead of build-tree configuration. Missing `PACKAGE_VERSION` is a hard build failure. Stale `MAKE_HOST` metadata affects diagnostics and reproducibility but not core build semantics.

## Test and Build Signals

Signals include successful configured builds, correct `make --version` output, and `$(MAKE_VERSION)` / `$(MAKE_HOST)` values matching the build configuration in makefile tests.
