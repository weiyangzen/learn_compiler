# Research: sources/musl/include/monetary.h

## Purpose
Declares POSIX monetary formatting with locale-sensitive variants. The file has 23 source lines and belongs to the musl public include surface, so its primary job is source compatibility and ABI/protocol vocabulary rather than implementation.

## Important APIs/Data Structures
Function declarations include `strfmon`, `strfmon_l`.

## Control Flow
There is no runtime control flow; this is a declaration/constant header. The compile-time path enters through the include guard, imports prerequisite headers, then exposes declarations. Feature-test branches add or suppress extension declarations depending on the caller's requested standards profile.

## Dependencies
Direct includes: `features.h`, `bits/alltypes.h`. `bits/alltypes.h` type requests: `ssize_t`, `size_t`, `locale_t`. Conditional surfaces depend on `__cplusplus`.

## Integration Points
Depends on `features.h`, `bits/alltypes.h` for prerequisite types, constants, or architecture-specific layout. Connects application source to libc implementation objects that provide the declared functions.

## Risks
architecture-specific `bits/` dependencies mean sizes or numeric values must stay synchronized with the target ABI; feature-test guards can unintentionally hide or expose declarations for strict C/POSIX builds.

## Test/Build Signals
Header self-consistency can be checked by compiling a translation unit that includes `sources/musl/include/monetary.h` under the default musl feature profile. Additional compile checks should cover strict ISO C, POSIX/XSI, BSD, GNU, and large-file feature macro combinations that this header branches on. Link/build signals come from libc objects exporting the declared symbols and from downstream programs compiling against these prototypes without conflicting declarations.
