# Research: sources/uclibc-ng/libc/inet/gai_strerror.c

## Purpose
Maps `getaddrinfo`/`getnameinfo` EAI error codes to human-readable strings.

## Important APIs/Data Structures
Exports `gai_strerror`. Uses a static table of EAI code/message pairs and returns a fallback string for unknown errors.

## Control Flow
The function scans the table for the supplied error code and returns the matching constant string; if no entry matches, it returns the unknown-error message.

## Dependencies
Depends on `<netdb.h>` for EAI constants and libc visibility macros for exported/hidden symbols.

## Integration Points
Used by applications and libc networking code to turn resolver/address errors into stable text. Selected by `libc/inet/Makefile.in` when IPv4 or IPv6 support is enabled.

## Risks
If new EAI constants are added elsewhere and the table is not updated, callers receive the generic fallback. Message text is ABI-visible to tests that compare strings.

## Test/Build Signals
Build with inet support enabled. Unit tests should check every EAI constant listed in the file plus an unknown value.
