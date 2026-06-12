# Research: sources/newlib-cygwin/newlib/libc/include/sys/_types.h

## Purpose
This is Newlib's internal type foundation for system and libc headers. It defines underscored implementation types such as `__pid_t`, `__off_t`, `__time_t`, `_ssize_t`, and `_mbstate_t` while letting `machine/_types.h` override target-specific choices.

## Important APIs/Data Structures
Important typedefs include block/file sizes, inode/device/user/group IDs, offsets, process IDs, `__size_t`, `_ssize_t`, `_mbstate_t`, `_iconv_t`, clock/time/timer IDs, socket-related types, and `__va_list`. `_mbstate_t` is the notable structure, storing a conversion count and either a wide character or byte buffer for multibyte conversion state.

## Control Flow
The header is entirely compile-time selection. It includes minimal `stddef.h` needs, `newlib.h`, `sys/config.h`, and `machine/_types.h`, then conditionally supplies defaults for every type not marked as machine-defined. Target branches adjust `pid_t`, `ino_t`, `mode_t`, `off_t`, `time_t`, and `size_t`-derived signed types.

## Dependencies
It depends on compiler predefined integer limits/types, Newlib configuration macros, and machine-level typedef override guards. It also uses `wint_t` from `stddef.h`.

## Integration Points
Public headers such as `sys/types.h`, `sys/_timeval.h`, `sys/timeb.h`, `sys/times.h`, `sys/reent.h`, and many POSIX wrappers build their public typedefs from these internal aliases.

## Risks
Changing any typedef can change public ABI for `stat`, `timeval`, `FILE`, sockets, and process APIs. The `#define unsigned signed` trick used to derive `_ssize_t` from `__SIZE_TYPE__` is intentionally narrow but fragile if moved or expanded.

## Test/Build Signals
Build signals include clean compilation across representative targets with and without machine overrides. ABI tests should verify public typedef sizes, signedness, and structure layouts derived from these types, especially `off_t`, `time_t`, `ssize_t`, `mode_t`, and `_mbstate_t`.
