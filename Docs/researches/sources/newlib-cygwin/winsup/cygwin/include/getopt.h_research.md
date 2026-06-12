# Research: sources/newlib-cygwin/winsup/cygwin/include/getopt.h

## Purpose
Declares short and long option parsing state, `struct option`, and the `getopt`, `getopt_long`, and `getopt_long_only` APIs.

## Important APIs/Data Structures
Important declarations include functions `getopt`, `getopt_long`, `getopt_long_only`; structs `option`; typedefs none declared; and macros/constants `__GETOPT_H__`, `__GETOPT_LONG_H__`, `HAVE_DECL_GETOPT`, `no_argument`, `required_argument`, `optional_argument`. The header role is public C/POSIX compatibility include, C/C++ linkage guarded declarations, function prototype provider, ABI data-layout provider.

## Control Flow
At compile time, the include path enters through the `__GETOPT_H__` guard; conditional blocks gate declarations on `_LIBC`, `__GETOPT_H__`, `__cplusplus`, `__INSIDE_CYGWIN__`, `__UNISTD_GETOPT__`, and 2 more; consumer control flow is external: callers allocate any required structures, invoke the declared API, and interpret returned status values or filled buffers.

## Dependencies
.

## Integration Points
Integrates as a libc-facing declaration header: applications include it to compile against functions implemented elsewhere in the Cygwin/Newlib runtime.

## Risks
structure and typedef changes can break ABI or binary compatibility; macro value changes can silently alter caller behavior or wire-format interpretation; feature-test or architecture guards can expose different APIs across builds.

## Test/Build Signals
compile a translation unit that includes this header under C and C++ modes when linkage guards are present; link callers against the Cygwin/Newlib runtime implementations for the declared functions; check `sizeof`, alignment, and field-offset expectations for exported structures on supported architectures; preprocessor tests should confirm important constants remain available with expected values.
