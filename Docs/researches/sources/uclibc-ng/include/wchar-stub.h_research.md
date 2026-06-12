# Research: sources/uclibc-ng/include/wchar-stub.h

## Purpose
Provides minimal wide-character definitions when uClibc-ng is built without full wide-character support.

## Important APIs/Data Structures
Defines `_WCHAR_H`, typedefs `wint_t` as `unsigned int`, and defines `WEOF` as `0xffffffffu`. It intentionally declares no wide-character functions.

## Control Flow
The guarded header exposes only the basic definitions required by the C environment and then exits.

## Dependencies
There are no includes. The file is self-contained.

## Integration Points
Used as the fallback `<wchar.h>` surface for configurations without `__UCLIBC_HAS_WCHAR__`, allowing code that only needs `wint_t` or `WEOF` to compile.

## Risks
Programs expecting real `<wchar.h>` APIs will compile only until they reference missing functions or types. The file must not accidentally expose more symbols than the disabled-wide-char configuration can implement.

## Test/Build Signals
Build with wide-character support disabled and verify that `wint_t` and `WEOF` compile while attempts to use full wide-character APIs fail as expected.
