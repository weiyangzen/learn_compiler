# Research: sources/musl/include/errno.h

## Purpose
Publishes the thread-local `errno` lvalue and imports the architecture-specific errno number table. The file has 27 source lines and belongs to the musl public include surface, so its primary job is source compatibility and ABI/protocol vocabulary rather than implementation.

## Important APIs/Data Structures
Function declarations include `__errno_location`. Function-like macros include `errno`.

## Control Flow
There is no runtime control flow; this is a declaration/constant header. The compile-time path enters through the include guard, imports prerequisite headers, then exposes declarations. Feature-test branches add or suppress extension declarations depending on the caller's requested standards profile.

## Dependencies
Direct includes: `features.h`, `bits/errno.h`. Conditional surfaces depend on `_GNU_SOURCE`, `__cplusplus`.

## Integration Points
Depends on `features.h`, `bits/errno.h` for prerequisite types, constants, or architecture-specific layout. Connects application source to libc implementation objects that provide the declared functions.

## Risks
`errno` must remain thread-local through `__errno_location`; replacing it with storage would break threaded callers and ABI assumptions.

## Test/Build Signals
Header self-consistency can be checked by compiling a translation unit that includes `sources/musl/include/errno.h` under the default musl feature profile. Additional compile checks should cover strict ISO C, POSIX/XSI, BSD, GNU, and large-file feature macro combinations that this header branches on. Link/build signals come from libc objects exporting the declared symbols and from downstream programs compiling against these prototypes without conflicting declarations.
