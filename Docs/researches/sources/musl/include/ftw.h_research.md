# Research: sources/musl/include/ftw.h

## Purpose
Declares file tree walking callbacks and flags for `ftw` and `nftw`. The file has 41 source lines and belongs to the musl public include surface, so its primary job is source compatibility and ABI/protocol vocabulary rather than implementation.

## Important APIs/Data Structures
Public records/enums include `FTW`. Function declarations include `ftw`, `nftw`. Representative object-like macros/constants include `FTW_F`, `FTW_D`, `FTW_DNR`, `FTW_NS`, `FTW_SL`, `FTW_DP`, `FTW_SLN`, `FTW_PHYS`, `FTW_MOUNT`, `FTW_CHDIR`, `FTW_DEPTH`, `ftw64`, `nftw64`.

## Control Flow
There is no runtime control flow; this is a declaration/constant header. The compile-time path enters through the include guard, imports prerequisite headers, then exposes declarations. Feature-test branches add or suppress extension declarations depending on the caller's requested standards profile.

## Dependencies
Direct includes: `features.h`, `sys/stat.h`. Conditional surfaces depend on `_LARGEFILE64_SOURCE`, `__cplusplus`.

## Integration Points
Depends on `features.h`, `sys/stat.h` for prerequisite types, constants, or architecture-specific layout. Connects application source to libc implementation objects that provide the declared functions. Provides compile-time constants and records consumed by system calls, parsers, or compatibility code.

## Risks
feature-test guards can unintentionally hide or expose declarations for strict C/POSIX builds; public structure layout is part of the source and often binary interface; macro constants must preserve standard, kernel, or wire-protocol numeric compatibility.

## Test/Build Signals
Header self-consistency can be checked by compiling a translation unit that includes `sources/musl/include/ftw.h` under the default musl feature profile. Additional compile checks should cover strict ISO C, POSIX/XSI, BSD, GNU, and large-file feature macro combinations that this header branches on. Link/build signals come from libc objects exporting the declared symbols and from downstream programs compiling against these prototypes without conflicting declarations.
