# Research: sources/musl/include/libgen.h

## Purpose
Declares POSIX pathname component helpers for directory and base-name extraction. The file has 15 source lines and belongs to the musl public include surface, so its primary job is source compatibility and ABI/protocol vocabulary rather than implementation.

## Important APIs/Data Structures
Function declarations include `dirname`, `basename`.

## Control Flow
There is no runtime control flow; this is a declaration/constant header. Feature-test branches add or suppress extension declarations depending on the caller's requested standards profile.

## Dependencies
Conditional surfaces depend on `__cplusplus`.

## Integration Points
Connects application source to libc implementation objects that provide the declared functions.

## Risks
feature-test guards can unintentionally hide or expose declarations for strict C/POSIX builds.

## Test/Build Signals
Header self-consistency can be checked by compiling a translation unit that includes `sources/musl/include/libgen.h` under the default musl feature profile. Additional compile checks should cover strict ISO C, POSIX/XSI, BSD, GNU, and large-file feature macro combinations that this header branches on. Link/build signals come from libc objects exporting the declared symbols and from downstream programs compiling against these prototypes without conflicting declarations.
