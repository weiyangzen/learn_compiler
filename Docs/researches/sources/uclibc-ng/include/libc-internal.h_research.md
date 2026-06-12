# Research: sources/uclibc-ng/include/libc-internal.h

## Purpose
Collects small internal libc build helpers for attributes, TLS model selection, hidden strerror prototypes, thread stubs, and utility macros.

## Important APIs/Data Structures
Defines `attribute_relro`, `attribute_tls_model_ie`, `ARRAY_SIZE()`, `and`, `without TLS`, `a fallback __thread macro. Under IS_IN_libc`, `it declares internal strerror variants`, `__uclibc_progname`, `and optionally __stack_chk_fail()`.

## Control Flow
Preprocessor flow is driven by build features: RELRO selects a section attribute; TLS selects initial-exec TLS or disables `__thread`; libc-internal builds get extra prototypes; non-threaded builds replace pthread mutex/cleanup calls with no-ops.

## Dependencies
Includes `<features.h>`, `<sys/cdefs.h>`, `and conditionally <stddef.h>`.

## Integration Points
Consumed by libc implementation files compiled with `IS_IN_libc`. It cooperates with `libc-symbols.h` hidden-prototype macros and uClibc feature configuration.

## Risks
The `__thread` fallback is invasive and must only appear in builds without TLS. Thread no-op macros can hide accidental locking assumptions in non-threaded builds.

## Test/Build Signals
Signals are successful libc builds across TLS/non-TLS, threaded/non-threaded, RELRO/non-RELRO, and SSP configurations.
