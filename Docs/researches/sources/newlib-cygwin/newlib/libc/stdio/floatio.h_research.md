# Research: sources/newlib-cygwin/newlib/libc/stdio/floatio.h

## Purpose
This file provides shared floating-point formatting constants for stdio conversion code. It belongs to Newlib's libc stdio layer and exposes either public stdio ABI, a reentrant `_r` entry point, an unlocked variant, or an internal helper used by those APIs.

## Important APIs/Data Structures
Visible function entry points are none visible in this file. Public-facing names in this file are none visible in this file. Important data structures and typedefs are none visible in this file. The file-level macros are `MAXEXP`, `MAXFRACT`, and key stream state appears through `FILE`, `_REENT`/global reentrancy state where referenced, and flags such as none visible in this file.

## Control Flow
This header/source fragment exposes declarations or constants consumed by neighboring stdio implementation files; runtime control flow is in the callers that include or reference it.

## Dependencies
This file no direct includes or helper calls beyond C preprocessing are visible. Locking and concurrency cues visible in the source are none visible in this file.

## Integration Points
It integrates with `stdio/Makefile.inc` controls when this translation unit is compiled. The public wrapper forms are generally omitted when `_REENT_ONLY` is defined, leaving the reentrant implementation for embedded configurations.

## Risks
the main risk is semantic drift from the C/POSIX stdio contract because these routines expose stable libc ABI. Edge cases around EOF, error flags, short transfers, and caller-supplied stream objects are especially important because other stdio routines compose on top of this behavior.

## Test/Build Signals
Expected signals include successful compilation under the `Makefile.inc` condition that lists the file; formatting tests for success, allocation/descriptor failure, and return counts; formatted-input tests for match counts, EOF, and conversion failure. Runtime tests should cover normal success, EOF/error returns, invalid arguments where the source checks them, and configuration variants such as `_REENT_ONLY`, `__SINGLE_THREAD__`, large-file, nano/full formatted-I/O, or unlocked builds when those macros affect the file.
