# Research: sources/uclibc-ng/libc/sysdeps/linux/common/acct.c

## Purpose
Conditionally exposes the BSD/XOpen `acct` process accounting syscall wrapper.

## Important APIs/Data Structures
Exports `acct(const char *filename)` via `_syscall1` when `__USE_BSD` or qualifying `__USE_XOPEN` is active.

## Control Flow
No runtime logic; feature-test macros decide whether the symbol is declared/compiled.

## Dependencies
Includes `<sys/syscall.h>` and `<unistd.h>`.

## Integration Points
Provides process accounting control for legacy/BSD-visible libc profiles.

## Risks
Feature visibility must match headers; exposing or hiding `acct` inconsistently can break builds using strict standards modes.

## Test/Build Signals
Compile under BSD/XOpen feature macro combinations; privileged runtime tests can validate enabling/disabling accounting where supported.

