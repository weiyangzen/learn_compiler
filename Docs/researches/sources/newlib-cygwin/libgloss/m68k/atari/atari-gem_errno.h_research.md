# Research: sources/newlib-cygwin/libgloss/m68k/atari/atari-gem_errno.h

## Purpose

Defines GEMDOS negative error codes and the conversion API used by Atari syscall wrappers.

## Important APIs and Data Structures

Declares constants such as `GEM_EFILNF`, `GEM_EPTHNF`, `GEM_EACCDN`, `GEM_EIHNDL`, `GEM_ENSMEM`, `GEM_EDRIVE`, `GEM_ENAMETOOLONG`, and `void gem_error_to_errno(int)`.

## Control Flow

This header only exposes constants. Callers compare trap return values with zero and pass negative results to `gem_error_to_errno`.

## Dependencies

Depends on GEMDOS error-number conventions and standard `errno` names being available in the implementation file.

## Integration Points

Included by nearly all Atari syscall files and paired with `atari-gem_errno.c` in `libatari-tos.a`.

## Risks

Incorrect mappings or duplicate aliases can produce misleading POSIX errno values. `GEM_ERANGE` and `GEM_ENAMETOOLONG` intentionally share -64, which limits distinction.

## Test and Build Signals

Signals are successful preprocessing and wrapper behavior that maps GEMDOS failures consistently across open/read/write/stat/path operations.
