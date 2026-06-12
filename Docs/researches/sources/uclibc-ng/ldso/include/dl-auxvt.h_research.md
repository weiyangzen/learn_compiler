# Research: sources/uclibc-ng/ldso/include/dl-auxvt.h

## Purpose
Declares dynamic-loader auxiliary-vector cache globals.

## Important APIs/Data Structures
Defines `AUX_MAX_AT_ID` as 40. Declares `_dl_auxvt[AUX_MAX_AT_ID]` for cached auxiliary vector entries and `_dl_auxv_start` as the start pointer for the raw aux vector.

## Control Flow
The guarded header only provides declarations; population and lookup happen elsewhere.

## Dependencies
Requires `ElfW(auxv_t)` to be visible before inclusion, normally through ELF/link headers included by ldso common headers.

## Integration Points
Included by `ldso.h` so startup, security, page-size, vDSO, and platform code can access auxv-derived data.

## Risks
The fixed maximum assumes AT IDs used by this loader fit below 40. New kernel auxv keys above this range would need handling outside the cache or a size change.

## Test/Build Signals
Build failures would show missing `ElfW(auxv_t)` context. Runtime loader tests should verify auxv-derived page size, secure mode, and vDSO discovery.
