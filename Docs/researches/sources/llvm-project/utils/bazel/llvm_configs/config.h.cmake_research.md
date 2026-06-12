# Research: sources/llvm-project/utils/bazel/llvm_configs/config.h.cmake

## Purpose
CMake template for LLVM's private `llvm/Config/config.h`, collecting configure-time feature probes and package metadata for LLVM implementation files.

## Important APIs/data structures
Defines or undefines a broad set of feature macros: backtrace/crash toggles, declarations like `HAVE_DECL_ARC4RANDOM`, dynamic loading, EH frame registration, libffi/libedit/libpfm, pthreads, malloc APIs, POSIX functions, headers, compiler runtime helpers, ICU/iconv, plugin/shared-library extensions, package strings, coverage, signposts, and platform probes.

## Control flow
The file is pure preprocessor configuration.  `#cmakedefine`, `#cmakedefine01`, and string substitutions are resolved by CMake into a guarded header that includes the exported `llvm-config.h` first.

## Dependencies
Depends on CMake checks and cache variables computed by LLVM's build system.  Generated users depend on platform headers and libraries matching the probed values.

## Integration points
Private LLVM source includes this generated header to choose implementation branches for support libraries, JIT loading, process handling, diagnostics, package reporting, and portability shims.

## Risks
Bad probe results can enable missing APIs or disable available optimizations.  Because many macros gate low-level support code, cross-compilation cache mistakes are especially risky.

## Test/build signals
A successful CMake configure must substitute all expected values.  Building LLVM support libraries plus tests for dynamic loading, backtraces, threading, timestamps, allocator statistics, and version output are key signals.
