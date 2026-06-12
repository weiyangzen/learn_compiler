# Research: sources/pahole/cmake/modules/FindDWARF.cmake

## Purpose
`FindDWARF.cmake` locates the DWARF/libdw and ELF development headers/libraries needed to build pahole's debug-info loaders and ELF manipulation code. It also probes for build-id support and generates `config.h`.

## Important APIs/Data Structures
- Output variables: `DWARF_INCLUDE_DIR`, `LIBDW_INCLUDE_DIR`, `DWARF_LIBRARY`, `ELF_LIBRARY`, `DWARF_LIBRARIES`, and `DWARF_FOUND`.
- CMake primitives: `find_path`, `find_library`, `check_library_exists`, `mark_as_advanced`, `include_directories`, and `configure_file`.
- Feature macro: `HAVE_DWFL_MODULE_BUILD_ID`, generated through `config.h.cmake`.

## Control Flow
The module checks cache variables to decide quiet mode, searches standard include/library paths for `dwarf.h`, `elfutils/libdw.h`, `libdw`/`libdwarf`, and `libelf`, then marks DWARF found only if all are present. When found, it sets `DWARF_LIBRARIES`, probes `dwfl_module_build_id` in `elf`, prints discovered paths unless quiet, adds include directories, and configures `config.h`. When required dependencies are missing, it prints Fedora/Red Hat package hints when possible and terminates with `FATAL_ERROR`.

## Dependencies
It depends on CMake's `CheckLibraryExists` module and system packages that provide elfutils/libdw, dwarf headers, and libelf.

## Integration Points
The resulting include directories and libraries are consumed by C targets that include `<gelf.h>`, libdw, and libelf APIs, including BTF/CTF loaders, encoders, `dutil.c`, and tooling such as `ctracer.c`. The configured `config.h` carries the build-id feature result.

## Risks
Hard-coded search paths may miss nonstandard install prefixes unless cache variables are supplied. The probe checks `dwfl_module_build_id` against `elf`, which is documented in a comment as distro-sensitive. The module calls `configure_file` into the source directory, which can mutate source-tree files during configuration. `include_directories` is global and can affect more targets than intended.

## Test/Build Signals
Positive configure signals are status messages showing all four discovered paths and `DWARF_FOUND=TRUE`. Negative signals include targeted missing-package messages and `Could NOT find some ELF and DWARF libraries`. A build using code that references `HAVE_DWFL_MODULE_BUILD_ID` validates the configured header.
