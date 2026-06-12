# Research: sources/uclibc-ng/include/utmpx.h

## Purpose
Declares Unix98/POSIX utmpx user accounting interfaces and GNU conversion helpers.

## Important APIs/Data Structures
Imports `struct utmpx and path constants from bits/utmpx.h`, `defines pid_t if needed`, `and under GNU mode defines UTMPX_FILE`, `WTMPX_FILE`, `and related aliases. Declares setutxent`, `endutxent`, `getutxent`, `getutxid`, `getutxline`, `and pututxline. GNU extensions include utmpxname`, `updwtmpx`, `getutmp`, `and getutmpx`.

## Control Flow
The file includes feature and time dependencies, exposes system layout, forward-declares `struct utmp` for GNU conversions, then declares cancellation-point style functions without `__THROW`.

## Dependencies
Depends on `features.h`, `sys/time.h`, `and bits/utmpx.h. GNU conversion declarations depend on the separate legacy struct utmp` type.

## Integration Points
Provides the standardized utmpx API used by login/session tooling and the GNU bridge between utmp and utmpx records.

## Risks
Cancellation behavior is intentionally reflected by missing `__THROW`; implementation changes should not silently alter that contract. ABI shape is delegated to `bits/utmpx.h`, so cross-architecture layout must be stable.

## Test/Build Signals
Compile under POSIX and GNU feature modes. Runtime tests should use alternate utmpx files, iterate records, write records, and verify utmp/utmpx conversion helpers where enabled.
