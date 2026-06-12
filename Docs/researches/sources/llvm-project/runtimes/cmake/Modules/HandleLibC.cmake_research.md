# Research: sources/llvm-project/runtimes/cmake/Modules/HandleLibC.cmake

## Purpose

`HandleLibC.cmake` defines interface targets representing the C library selected for LLVM runtime builds.

## Important APIs and Data Structures

It defines `RUNTIMES_SUPPORTED_C_LIBRARIES`, cache variable `RUNTIMES_USE_LIBC`, and interface targets `runtimes-libc-headers`, `runtimes-libc-static`, and `runtimes-libc-shared`.

## Control Flow

The file exits early if targets already exist, validates `RUNTIMES_USE_LIBC`, creates empty interface targets for `system`, or wires the targets to in-tree `libc-headers`, `libc`, and `libm` for `llvm-libc`. It also probes `-nostdlibinc` and conditionally applies kernel header include paths.

## Dependencies

It depends on CMake interface targets, `check_cxx_compiler_flag()`, optional LLVM libc targets, and variables such as `LIBC_KERNEL_HEADERS` and `CXX_SUPPORTS_NOLIBC_FLAG`.

## Integration Points

Runtime subprojects can link against these abstract targets instead of hard-coding a system or in-tree libc choice.

## Risks

Only `system` and `llvm-libc` branches are implemented despite the supported list mentioning `picolibc` and `newlib`. Missing in-tree libc targets produce header-only/static interface targets with partial behavior.

## Test and Build Signals

Signals include successful CMake configuration for supported `RUNTIMES_USE_LIBC` values, consumers resolving interface targets, and correct `-nostdlibinc`/`-nolibc` behavior when LLVM libc is selected.
