# Research: sources/llvm-project/third-party/benchmark/cmake/thread_safety_attributes.cpp

## Purpose

`thread_safety_attributes.cpp` probes whether benchmark's mutex header compiles with thread-safety attributes enabled.

## Important APIs and Data Structures

It defines `HAVE_THREAD_SAFETY_ATTRIBUTES` and includes `../src/mutex.h`.

## Control Flow

The program has an empty `main()`. The feature check succeeds if the compiler accepts the annotated mutex header.

## Dependencies

It depends on benchmark's `src/mutex.h` and compiler support for the thread-safety attribute syntax used there.

## Integration Points

The top-level benchmark CMake runs this after detecting `-Wthread-safety`, allowing annotated locking code to be enabled or checked.

## Risks

The probe is sensitive to include-directory setup passed by the caller. It validates syntax acceptance, not the semantic quality of emitted thread-safety diagnostics.

## Test and Build Signals

Signals include successful compilation and `HAVE_THREAD_SAFETY_ATTRIBUTES` being set by the feature-check machinery.
