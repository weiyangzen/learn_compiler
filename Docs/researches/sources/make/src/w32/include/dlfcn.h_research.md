# Research: sources/make/src/w32/include/dlfcn.h

## Purpose

`w32/include/dlfcn.h` declares a small POSIX `dlfcn` compatibility API for GNU Make's Windows build.

## Important APIs and Data Structures

- Defines compatibility flags `RTLD_LAZY`, `RTLD_NOW`, and `RTLD_GLOBAL`.
- Declares `dlopen()`, `dlsym()`, `dlerror()`, and `dlclose()`.

## Control Flow

There is no runtime control flow in this header. It provides declarations and constants used by Windows compatibility code and loadable-object support.

## Dependencies

The header has no external includes in this file. The implementation in `w32/compat/posixfcn.c` maps these APIs to Win32 `LoadLibrary`, `GetProcAddress`, `FormatMessage`, and `FreeLibrary`.

## Integration Points

GNU Make's dynamic extension loading code can use a Unix-like API on Windows by including this header when `MAKE_LOAD` is enabled.

## Risks

The constants provide source compatibility but do not imply full POSIX dynamic-loader semantics on Windows. Callers must not assume `RTLD_GLOBAL` or lazy binding behave as they would on ELF systems.

## Test and Build Signals

Signals include Windows builds with `MAKE_LOAD`, successful compilation of load support against this header, and runtime extension loading tests that call all four declared functions.
