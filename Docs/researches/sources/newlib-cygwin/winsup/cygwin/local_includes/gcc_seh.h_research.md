# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/gcc_seh.h

## Purpose

`gcc_seh.h` defines the Windows structured exception handling status codes used by GCC exception unwinding. It gives Cygwin code stable symbolic names for GCC throw, unwind, and forced-unwind exception codes.

The file is a small compatibility bridge to the encoding used by GCC's `libgcc/unwind-seh.c`.

## Important APIs and Data Structures

The header defines only preprocessor constants:

- `STATUS_USER_DEFINED`: the user-defined NTSTATUS bit, `1U << 29`.
- `GCC_MAGIC`: the encoded ASCII magic value for `GCC`.
- `GCC_EXCEPTION(TYPE)`: a macro that combines the user-defined bit, an exception type byte shifted into bits 24 and above, and `GCC_MAGIC`.
- `STATUS_GCC_THROW`: GCC exception code for normal C++ exception throws.
- `STATUS_GCC_UNWIND`: GCC exception code for unwind activity.
- `STATUS_GCC_FORCED`: GCC exception code for forced unwinding.

There are no functions or structs. The header's API is the numeric identity of the generated status codes.

## Control Flow

Code that handles Windows SEH exceptions can compare an exception record's status code against `STATUS_GCC_THROW`, `STATUS_GCC_UNWIND`, or `STATUS_GCC_FORCED`. The macro expansion ensures all GCC-specific codes share the same user-defined and magic-code pattern while differing by type.

The control-flow significance is external to this header: the defined constants let exception filters, unwind dispatch, or diagnostics recognize GCC-managed exception traffic and avoid treating it as an unrelated Windows fault.

## Dependencies

The file has `#pragma once` and no includes. It depends only on integer macro evaluation and character literal encoding for `'G'`, `'C'`, and `'C'`.

The comment states the encoding comes from GCC's `libgcc/unwind-seh.c`, so compatibility with GCC's implementation is the key external dependency.

## Integration Points

This header integrates Cygwin runtime exception handling with GCC-generated SEH unwinding. Any Cygwin code that must distinguish GCC C++ exceptions or forced unwinds from other NT exceptions can include this file and use the symbolic constants.

It also provides a local single source of truth so Cygwin code does not duplicate the magic status-code expression in multiple exception-handling sites.

## Risks

The main risk is drift from GCC's actual encoding. If GCC changes `libgcc/unwind-seh.c` status codes and this header is not updated, Cygwin exception filters may misclassify GCC exceptions.

Because the macro uses character literal shifts and integer bit composition, assumptions about width and unsigned behavior matter. The `1U` in `STATUS_USER_DEFINED` keeps the user-defined bit unsigned, but users should still treat the resulting values as status-code constants rather than signed application integers.

Misusing these constants to catch or suppress all exceptions with the same bit pattern could hide real faults. Callers should compare exact codes when they need GCC exception recognition.

## Test and Build Signals

Build signals are straightforward: all consumers should compile without requiring additional includes.

Runtime signals require exception tests on SEH-based builds: C++ throw/catch should work, stack unwinding should not be mistaken for fatal signals, and forced-unwind paths such as thread cancellation or runtime unwinding should be recognized where Cygwin expects GCC SEH codes. Diagnostic or exception-filter tests can assert that `GCC_EXCEPTION(0)`, `GCC_EXCEPTION(1)`, and `GCC_EXCEPTION(2)` match the constants used by libgcc.
