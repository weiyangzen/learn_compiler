# Research: sources/llvm-project/runtimes/cmake/android/Arch-x86_64.cmake

## Purpose

`Arch-x86_64.cmake` is an Android runtimes toolchain fragment for x86_64.

## Important APIs and Data Structures

It includes `Common.cmake`, sets `CMAKE_SYSTEM_PROCESSOR` to `x86_64`, sets ASM/C/CXX compiler target triples to `x86_64-linux-android23`, and sets `ANDROID_NATIVE_API_LEVEL` to `23`.

## Control Flow

The file applies common Android settings and caches the x86_64-specific processor, compiler targets, and API level.

## Dependencies

It depends on `Common.cmake` and a compiler driver capable of the x86_64 Android target.

## Integration Points

It is selected for Android x86_64 runtime cross-builds.

## Risks

Hard-coded API level 23 can be wrong for consumers needing different platform behavior. The fragment does not validate the target until later compiler checks.

## Test and Build Signals

Signals include CMake using `Android` system mode and compiler invocations carrying `x86_64-linux-android23`.
