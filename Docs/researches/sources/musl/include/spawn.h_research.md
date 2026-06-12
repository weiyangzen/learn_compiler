# Research: sources/musl/include/spawn.h

## Purpose
Declares POSIX process spawn attributes, file actions, flags, and `posix_spawn` entry points. The file has 83 source lines and belongs to the musl public include surface, so its primary job is source compatibility and ABI/protocol vocabulary rather than implementation.

## Important APIs/Data Structures
Typedefs include `posix_spawnattr_t`, `posix_spawn_file_actions_t`. Function declarations include `posix_spawnattr_init`, `posix_spawnattr_destroy`, `posix_spawnattr_setflags`, `posix_spawnattr_getflags`, `posix_spawnattr_setpgroup`, `posix_spawnattr_getpgroup`, `posix_spawnattr_setsigmask`, `posix_spawnattr_getsigmask`, `posix_spawnattr_setsigdefault`, `posix_spawnattr_getsigdefault`, `posix_spawnattr_setschedparam`, `posix_spawnattr_getschedparam`, `posix_spawnattr_setschedpolicy`, `posix_spawnattr_getschedpolicy`, `posix_spawn_file_actions_init`, `posix_spawn_file_actions_destroy`, `posix_spawn_file_actions_addopen`, `posix_spawn_file_actions_addclose`, plus 3 more. Representative object-like macros/constants include `POSIX_SPAWN_RESETIDS`, `POSIX_SPAWN_SETPGROUP`, `POSIX_SPAWN_SETSIGDEF`, `POSIX_SPAWN_SETSIGMASK`, `POSIX_SPAWN_SETSCHEDPARAM`, `POSIX_SPAWN_SETSCHEDULER`, `POSIX_SPAWN_USEVFORK`, `POSIX_SPAWN_SETSID`.

## Control Flow
There is no runtime control flow; this is a declaration/constant header. The compile-time path enters through the include guard, imports prerequisite headers, then exposes declarations. Feature-test branches add or suppress extension declarations depending on the caller's requested standards profile.

## Dependencies
Direct includes: `features.h`, `bits/alltypes.h`. `bits/alltypes.h` type requests: `mode_t`, `pid_t`, `sigset_t`. Conditional surfaces depend on `_GNU_SOURCE`, `_BSD_SOURCE`, `__cplusplus`.

## Integration Points
Depends on `features.h`, `bits/alltypes.h` for prerequisite types, constants, or architecture-specific layout. Connects application source to libc implementation objects that provide the declared functions. Provides compile-time constants and records consumed by system calls, parsers, or compatibility code.

## Risks
architecture-specific `bits/` dependencies mean sizes or numeric values must stay synchronized with the target ABI; feature-test guards can unintentionally hide or expose declarations for strict C/POSIX builds; macro constants must preserve standard, kernel, or wire-protocol numeric compatibility.

## Test/Build Signals
Header self-consistency can be checked by compiling a translation unit that includes `sources/musl/include/spawn.h` under the default musl feature profile. Additional compile checks should cover strict ISO C, POSIX/XSI, BSD, GNU, and large-file feature macro combinations that this header branches on. Link/build signals come from libc objects exporting the declared symbols and from downstream programs compiling against these prototypes without conflicting declarations.
