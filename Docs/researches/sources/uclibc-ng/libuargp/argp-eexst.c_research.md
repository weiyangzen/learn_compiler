# Research: sources/uclibc-ng/libuargp/argp-eexst.c

## Purpose

`argp-eexst.c` defines the default argp parser error exit status.

## Important APIs/Data Structures

The key object is `error_t argp_err_exit_status = EX_USAGE` from `<sysexits.h>`.

## Control Flow

There is no runtime control flow. Argp error paths read this global when deciding the exit code for parsing failures.

## Dependencies

It depends on `<argp.h>` for `error_t` and `<sysexits.h>` for `EX_USAGE`.

## Integration Points

It integrates with argp parse/error handling in the rest of libuargp and keeps glibc-compatible global behavior.

## Risks

Changing the default affects process exit behavior for all argp users. Because it is global, applications can override it at runtime.

## Test/Build Signals

Signals are successful symbol linkage and parser tests that trigger an error and observe `EX_USAGE` unless overridden.
