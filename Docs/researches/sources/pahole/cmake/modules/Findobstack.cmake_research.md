# Research: sources/pahole/cmake/modules/Findobstack.cmake

## Purpose
`Findobstack.cmake` detects whether an external obstack library is available or whether obstack support should be assumed to come from libc. It supports builds on glibc and non-glibc systems that provide obstack separately.

## Important APIs/Data Structures
- Output variables: `OBSTACK_LIBRARY` and `OBSTACK_FOUND`.
- CMake primitives: `find_library`, `mark_as_advanced`, and `configure_file`.
- It includes `CheckLibraryExists`, but no symbol-level check is performed in this file.

## Control Flow
The module searches standard library paths for `libobstack`. If found, it sets `OBSTACK_FOUND`, preserves the library path, and assigns `CMAKE_REQUIRED_LIBRARIES`. If not found, it clears `OBSTACK_LIBRARY`, still sets `OBSTACK_FOUND`, and reports that obstack is assumed to be in libc. It marks the cache variable advanced, configures `config.h`, and prints completion.

## Dependencies
It depends on CMake and either libc-provided obstack support or an external obstack library. The actual code using obstack is outside this listed file set, but this module contributes to the global pahole build.

## Integration Points
Build scripts can consume `OBSTACK_LIBRARY` when linking targets that use obstack. The module is part of the CMake dependency-discovery layer alongside `FindDWARF.cmake` and `Findargp.cmake`.

## Risks
The libc fallback is optimistic and not verified by a compile/link probe. Search paths are hard-coded. `configure_file` writes `config.h` in the source directory and can cause generated-file churn during configuration.

## Test/Build Signals
Configure output reports either a found obstack library path or the libc assumption. The practical signal is successful linking of targets that use obstack symbols.
