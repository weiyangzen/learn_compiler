# Research: sources/newlib-cygwin/winsup/testsuite/libltp/include/search_path.h

## Purpose
Declares a helper for locating commands through a search path.

## Important APIs/data structures
Declares `search_path(const char *cmd, const char *res_path, int access_mode, int fullpath)`.

## Control flow
Callers ask the helper to locate a command with a requested access mode and full-path behavior.

## Dependencies
Implementation is another `libltp` source; depends on environment `PATH` and `access`-style checks.

## Integration points
Used by tests needing external helper binaries.

## Risks
The `res_path` parameter is declared `const` despite likely output-buffer use, reflecting legacy prototype looseness; PATH search is environment-sensitive.

## Test/build signals
Build signal is `libltp.a`; runtime signal is tests locating commands reliably.
