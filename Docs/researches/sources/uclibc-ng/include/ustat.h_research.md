# Research: sources/uclibc-ng/include/ustat.h

## Purpose
Provides the legacy `<ustat.h>` public include by delegating entirely to `<sys/ustat.h>`.

## Important APIs/Data Structures
No APIs or structures are declared directly here. The visible `ustat` interface and any `struct ustat` definition come from `sys/ustat.h`.

## Control Flow
The header performs a single preprocessor include and has no guards or conditional logic of its own.

## Dependencies
Depends solely on `sys/ustat.h`. Any feature-test behavior, ABI shape, and include guards are owned by that target header.

## Integration Points
This is a compatibility shim for code that includes `<ustat.h>` instead of `<sys/ustat.h>`.

## Risks
Because it has no guard, repeated inclusion depends on the delegated header being guarded. Any removal of `sys/ustat.h` compatibility breaks legacy callers.

## Test/Build Signals
A minimal compile test including `<ustat.h>` should be enough to confirm the shim. Full behavior depends on tests for `sys/ustat.h`.
