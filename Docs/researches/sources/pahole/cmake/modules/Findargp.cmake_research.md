# Research: sources/pahole/cmake/modules/Findargp.cmake

## Purpose
`Findargp.cmake` determines whether an external `argp` library is needed or whether argp support can be assumed to come from libc. It supports portability between glibc systems and systems that package argp separately.

## Important APIs/Data Structures
- Output variables: `ARGP_LIBRARY` and `ARGP_FOUND`.
- CMake primitives: `find_library`, `mark_as_advanced`, and `configure_file`.
- It includes `CheckLibraryExists`, although this module does not actually call `check_library_exists`.

## Control Flow
The module enters quiet mode if `ARGP_LIBRARY` is already cached, searches common library paths for `libargp`, sets `ARGP_FOUND` and `CMAKE_REQUIRED_LIBRARIES` when found, otherwise clears `ARGP_LIBRARY`, marks `ARGP_FOUND` true anyway, and prints that argp is assumed to be in libc. It configures `config.h` and prints completion status.

## Dependencies
It depends on CMake and optionally on an external argp library. Source files such as `codiff.c` and `ctracer.c` include `<argp.h>` and need argp symbols at compile/link time.

## Integration Points
The module feeds build configuration for command-line tools using argp. If `ARGP_LIBRARY` is set, build logic can link it; otherwise the build relies on libc providing argp.

## Risks
The fallback sets `ARGP_FOUND` without compiling or linking a test against libc, so systems without libc argp and without `libargp` may fail later at compile or link time. Like the other find modules, it configures `config.h` into the source tree. Search paths are fixed and may miss custom prefixes.

## Test/Build Signals
Configure output either reports `Found argp library: ...` or `Assuming argp is in libc`. The real validation is compiling and linking argp-using binaries such as `codiff` and `ctracer`.
