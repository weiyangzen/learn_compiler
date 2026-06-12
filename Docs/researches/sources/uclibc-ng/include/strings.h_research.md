# Research: sources/uclibc-ng/include/strings.h

## Purpose

`strings.h` provides BSD/POSIX legacy string declarations and compatibility macros, kept in sync with the overlapping portions of `string.h`.

## Important APIs and Data Structures

It conditionally exposes `bcopy`, `bzero`, `bcmp`, `index`, `rindex as functions or macros`, `plus ffs`, `GNU ffsl/ffsll`, `strcasecmp`, `strncasecmp`, `and optional locale-specific strcasecmp_l/strncasecmp_l`.

## Control Flow

Header control flow avoids redefining content already provided by `<string.h>` when BSD mode is active, and selects legacy function declarations versus macro replacements based on uClibc configuration.

## Dependencies

Dependencies are `<features.h>`, `<stddef.h>`, `optional <xlocale.h>`, `and`, `for macro replacements`, `declarations from <string.h>` must be visible to consumers.

## Integration Points

It integrates with old BSD source, POSIX utilities using case-insensitive comparisons, and compatibility builds that include `<strings.h>` directly.

## Risks

Risks include including it from `_LIBC`, which this header rejects with `#error`, and macro forms changing addressability or evaluation expectations for legacy functions.

## Test and Build Signals

Signals include compiling legacy BSD users, strict tests for case-insensitive comparison behavior, and ensuring libc-internal files include `<string.h>` rather than `<strings.h>`.
