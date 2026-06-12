# Research: sources/llvm-project/runtimes/cmake/android/Common.cmake

## Purpose

`Common.cmake` provides shared Android CMake system settings for the runtime architecture fragments.

## Important APIs and Data Structures

It sets cached `CMAKE_SYSTEM_NAME` to `Android` and `CMAKE_SYSTEM_VERSION` to `1`.

## Control Flow

Architecture-specific files include this fragment before setting processor and compiler target triples.

## Dependencies

It depends only on CMake toolchain-variable semantics.

## Integration Points

This file is common setup for `Arch-arm.cmake`, `Arch-arm64.cmake`, `Arch-x86.cmake`, and `Arch-x86_64.cmake`.

## Risks

Setting `CMAKE_SYSTEM_VERSION` to `1` intentionally inhibits CMake's built-in Android NDK support. That is useful for non-NDK runtimes builds but wrong if a consumer expects NDK-managed behavior.

## Test and Build Signals

Signals include CMake entering Android cross-compilation mode while avoiding automatic NDK path/toolchain injection.
