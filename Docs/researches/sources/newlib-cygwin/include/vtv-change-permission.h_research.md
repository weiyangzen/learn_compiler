# Research: sources/newlib-cygwin/include/vtv-change-permission.h

## Purpose
Declares the VTV runtime hook for changing virtual table verification memory permissions and defines page-size constants used by that support.

## Important APIs/Data Structures
Defines permission constants `__VLTP_READ_ONLY` and `__VLTP_READ_WRITE`, declares `__VLTChangePermission(int)`, and sets `VTV_PAGE_SIZE` based on FreeBSD, VxWorks, or default behavior.

## Control Flow
Callers request a permission mode by passing one of the defined constants to `__VLTChangePermission`. The implementation changes memory protection for VTV tables.

## Dependencies
Uses C++ linkage syntax when compiled as C++. The actual permission-changing implementation is external and platform-specific.

## Integration Points
Used by GCC VTV runtime or generated verification support to protect and unprotect tables during initialization or updates.

## Risks
Incorrect page-size assumptions can break memory protection alignment. Permission changes are security-sensitive and must match platform `mprotect` semantics. The header exposes a low-level global function name.

## Test/Build Signals
Runtime tests should verify permission transitions on supported OSes, page alignment, repeated calls, and failures when writing read-only VTV pages.
