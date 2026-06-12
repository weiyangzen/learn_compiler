# Research: sources/uclibc-ng/libuargp/argp-fmtstream.h

## Purpose

`argp-fmtstream.h` declares and inlines the argp formatted stream abstraction used for wrapping help text.

## Important APIs/Data Structures

Important data structures and APIs include `argp_fmtstream_t`, `struct argp_fmtstream`, `argp_make_fmtstream`, `argp_fmtstream_free`, put/write/printf helpers, margin getters/setters, `argp_fmtstream_point`, `_argp_fmtstream_update`, and `_argp_fmtstream_ensure`.

## Control Flow

Compile-time flow either wraps an external `line_wrap_stream` implementation or, in uClibc's disabled-linewrap configuration, declares the local struct and functions. Under optimization it provides extern-inline write, put, margin, and point helpers that call update/ensure as needed.

## Dependencies

It depends on stdio, string, unistd, compiler attribute support, and the implementation in `argp-fmtstream.c` plus out-of-line inline bodies in `argp-fs-xinl.c`.

## Integration Points

The header is included by argp formatting code and by `argp-fs-xinl.c` to emit real definitions for inline functions.

## Risks

Inline/out-of-line consistency is the main risk. The linewrap compatibility path is intentionally disabled here, so code must build against the local struct layout.

## Test/Build Signals

Signals include successful optimized and non-optimized builds, no missing inline symbols, and help-output wrapping tests.
