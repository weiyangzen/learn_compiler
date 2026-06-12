# Research: sources/llvm-project/third-party/benchmark/cmake/pthread_affinity.cpp

## Purpose

`pthread_affinity.cpp` probes whether pthread CPU affinity APIs are available and usable.

## Important APIs and Data Structures

It uses `cpu_set_t`, `CPU_ZERO`, `CPU_SET`, `CPU_CLR`, `CPU_SETSIZE`, `pthread_self()`, `pthread_getaffinity_np()`, and `pthread_setaffinity_np()`.

## Control Flow

`main()` initializes a CPU set, toggles all CPU bits, obtains the current thread, attempts to get and set its affinity, and returns any nonzero pthread error code.

## Dependencies

It depends on `<pthread.h>` and non-portable affinity extensions commonly available on Linux/glibc-style platforms.

## Integration Points

`CXXFeatureCheck.cmake` uses it for `HAVE_PTHREAD_AFFINITY`, which gates benchmark support for thread affinity features.

## Risks

The `_np` APIs are non-portable. Runtime permission or platform constraints can make the run fail even when compilation succeeds.

## Test and Build Signals

Signals include successful compilation and zero exit status from the probe, leading to `HAVE_PTHREAD_AFFINITY`.
