# Research: sources/uclibc-ng/include/memory.h

## Purpose
Provides the SVID `<memory.h>` compatibility header by forwarding to `<string.h>` memory functions.

## Important APIs/Data Structures
No declarations are authored directly here. It exposes whatever memory/string APIs `<string.h> provides`, `such as memcpy`, `memmove`, `memset`, `memcmp`, and related functions.

## Control Flow
The only control flow is include-guard handling and a guard that avoids reincluding `<string.h>` if `_STRING_H` is already defined.

## Dependencies
Depends on `<features.h>` and `<string.h>`.

## Integration Points
Supports legacy source that includes `<memory.h>` rather than `<string.h>`.

## Risks
Any behavioral or declaration issue belongs to `<string.h>`, but the conditional include means unusual external `_STRING_H` definitions could suppress the actual declarations.

## Test/Build Signals
A compile-only test including `<memory.h>` and using `memcpy()` and `memset()` confirms the shim works.
