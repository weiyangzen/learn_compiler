# Research: sources/sparse/version.c

## Purpose

`version.c` publishes the Sparse version string used by command-line tools and diagnostics.

## Important APIs and Data Structures

The only API is the global `const char *sparse_version`, initialized from the `SPARSE_VERSION` macro after including `lib.h` and `version.h`.

## Control Flow

There is no runtime branching. The compiler resolves `SPARSE_VERSION` at build time, stores the string pointer, and other Sparse code reads it when reporting versions.

## Dependencies

It depends on `lib.h` and `version.h` for declarations and the generated/versioned `SPARSE_VERSION` macro.

## Integration Points

This file integrates with Sparse binaries that expose `--version` or embed version information in diagnostics and build metadata.

## Risks

If the macro definition and this exported symbol diverge, binaries can report stale or missing version information. Because the file is tiny, include-order and generated-header availability are the main build risks.

## Test and Build Signals

The relevant signal is successful Sparse compilation/linking and any version-reporting smoke test that reads `sparse_version`.
