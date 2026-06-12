# Research: sources/musl/include/malloc.h

## Purpose
Provides GNU-compatible allocation introspection and tuning declarations around musl's allocator surface. The file has 25 source lines and belongs to the musl public include surface, so its primary job is source compatibility and ABI/protocol vocabulary rather than implementation.

## Important APIs/Data Structures
Function declarations include `malloc`, `calloc`, `realloc`, `free`, `valloc`, `memalign`, `malloc_usable_size`.

## Control Flow
There is no runtime control flow; this is a declaration/constant header. The compile-time path enters through the include guard, imports prerequisite headers, then exposes declarations. Feature-test branches add or suppress extension declarations depending on the caller's requested standards profile.

## Dependencies
Direct includes: `bits/alltypes.h`. `bits/alltypes.h` type requests: `size_t`. Conditional surfaces depend on `__cplusplus`.

## Integration Points
Depends on `bits/alltypes.h` for prerequisite types, constants, or architecture-specific layout. Connects application source to libc implementation objects that provide the declared functions.

## Risks
architecture-specific `bits/` dependencies mean sizes or numeric values must stay synchronized with the target ABI; feature-test guards can unintentionally hide or expose declarations for strict C/POSIX builds.

## Test/Build Signals
Header self-consistency can be checked by compiling a translation unit that includes `sources/musl/include/malloc.h` under the default musl feature profile. Additional compile checks should cover strict ISO C, POSIX/XSI, BSD, GNU, and large-file feature macro combinations that this header branches on. Link/build signals come from libc objects exporting the declared symbols and from downstream programs compiling against these prototypes without conflicting declarations.
