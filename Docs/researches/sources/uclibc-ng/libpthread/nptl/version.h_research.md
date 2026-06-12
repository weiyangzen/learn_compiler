# Research: sources/uclibc-ng/libpthread/nptl/version.h

## Purpose

`version.h` defines the NPTL version string used by libpthread and libthread_db compatibility checks.

## Important APIs/Data Structures

The single API is `VERSION`, built from `__UCLIBC_MAJOR__`, `__UCLIBC_MINOR__`, and `__UCLIBC_SUBLEVEL__` through `__stringify`.

## Control Flow

The header has compile-time-only flow: each includer receives the configured uClibc-ng version literal.

## Dependencies

It depends on version macros supplied by the uClibc build configuration and stringification support.

## Integration Points

It integrates with `td_ta_new.c`, which compares the inferior's `nptl_version` against this literal, and with version banner code.

## Risks

If the version macro does not match the `nptl_version` exported by libpthread, debuggers will reject the target with `TD_VERSION` even when layouts are otherwise compatible.

## Test/Build Signals

Build signals are successful preprocessing anywhere `VERSION` is included. Runtime signal is successful `td_ta_new` attachment to a matching libpthread.
