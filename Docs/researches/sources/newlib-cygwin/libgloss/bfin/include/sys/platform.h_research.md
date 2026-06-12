# Research: sources/newlib-cygwin/libgloss/bfin/include/sys/platform.h

## Purpose

`sys/platform.h` is the generic public wrapper for Blackfin platform-specific register headers. It hides the direct `_adi_platform.h` include behind a stable include name.

## Important APIs/Data Structures

- The file exports no functions, types, or constants of its own.
- Its only functional API is `#include <sys/_adi_platform.h>` inside `_PLATFORM_H` include guards.

## Control Flow

The header has a single include guard. If `_PLATFORM_H` is not defined, it defines it and includes `sys/_adi_platform.h`; otherwise it contributes nothing.

## Dependencies

The file depends directly on `sys/_adi_platform.h`, which in turn depends on processor and assembler target macros to select chip-specific headers.

## Integration Points

Application, runtime, BSP, and driver code can include `sys/platform.h` instead of selecting chip-specific `cdef*.h` or `def*.h` headers manually. It is the stable entry point into the platform-selection logic.

## Risks

Because this file delegates all selection to `_adi_platform.h`, incorrect or missing target macros still surface here as wrong header selection or a processor-not-supported error. The wrapper itself adds no validation beyond its include guard.

## Test/Build Signals

A build smoke test should include `sys/platform.h` under at least one supported target macro and verify that preprocessing reaches the expected chip header. A missing processor macro should fail through `_adi_platform.h`.
