# Research: sources/llvm-project/utils/bazel/llvm-project-overlay/llvm/include/llvm/Config/config.h

## Purpose
Provides Bazel's manual LLVM private configuration header, replacing CMake-generated `llvm/Config/config.h` for symbols considered stable across supported Bazel platforms.

## Important APIs/data structures
Defines LLVM feature and package macros including `ENABLE_BACKTRACES`, `ENABLE_CRASH_OVERRIDES`, `LLVM_ENABLE_CRASH_DUMPS`, `HAVE_DECL_*`, POSIX function availability, pthread support, package strings, GlobalISel coverage, Xcode signposts, and Windows aliases for `stricmp` and `strdup`.

## Control flow
After `CONFIG_H` guarding it includes `llvm/Config/llvm-config.h`, declares many fixed macros, leaves platform-specific symbols to Bazel defines in comments, and applies `_WIN32` conditionals for C runtime name mapping.

## Dependencies
Depends on the companion Bazel overlay `llvm-config.h` and on Bazel `cc_library` defines for host triples, headers, zlib, malloc variants, sysexits, and other platform-dependent probes.

## Integration points
Included by LLVM implementation files under the source tree.  It is the Bazel-side ABI and feature contract for code paths normally controlled by CMake configure checks.

## Risks
Incorrect hard-coded availability macros can select unsupported code paths on a host.  The manual list is visibly behind the CMake template for some newer symbols, so drift is a maintenance risk.

## Test/build signals
Bazel compilation of LLVM support libraries is the first signal.  Runtime tests for backtrace, crash handling, threading, dynamic loading, timestamps, and package/version reporting provide behavioral coverage.
