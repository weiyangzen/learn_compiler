# Research: sources/newlib-cygwin/newlib/libc/stdlib/malloptr.c

## Purpose

`malloptr.c` selects the reentrant `mallopt` tuning implementation from the shared allocator source.

## Important APIs/Data Structures

- The generated API is the `_mallopt_r`-style allocator tuning function selected by `DEFINE_MALLOPT`.

## Control Flow

This file only defines `DEFINE_MALLOPT` and includes `_mallocr.c`; option parsing and allocator-parameter changes are implemented in the included source.

## Dependencies

`_mallocr.c` provides option constants, state mutation, and validation.

## Integration Points

Public `mallopt()` wrappers and embedded users use the emitted function to tune allocator thresholds and behavior.

## Risks

- Unsupported or invalid options must be rejected consistently with the allocator core.
- Tuning changes can affect fragmentation, trimming, and heap growth across all later allocations.

## Test/Build Signals

Tests should build the object without duplicate symbols, call supported and unsupported options, and verify changed parameters affect allocator behavior where observable.
