# Research: sources/valgrind/coregrind/m_debuginfo/priv_readmacho.h

## Purpose

`priv_readmacho.h` declares Mach-O debug-information reader interfaces for Darwin targets. It covers Mach-O identification, RW segment counting, memory-backed images, and the central Mach-O debug-info loader.

## Important APIs/data structures

- `ML_(check_macho_and_get_rw_loads)` checks a Mach-O file descriptor and returns the number of RW load segments.
- `ML_(check_macho_and_get_rw_loads_from_memory)` performs the same kind of check against an in-memory buffer.
- `ML_(read_macho_debug_info)` reads Mach-O symbols, line information, CFI, filenames, and related records into a `DebugInfo`.
- `DebugInfo` is the mutable destination, named `si` in the reader declaration.

## Control flow

Darwin mapping notifications use the check functions to validate candidate objects and track mapping readiness. Once ready, `ML_(read_macho_debug_info)` finds Mach-O sections and translates available debug records into the common `DebugInfo` tables. Memory-backed checking supports cases such as Darwin shared cache or in-memory object data.

## Dependencies

The header includes `pub_core_basics.h` for `SizeT` and `pub_core_debuginfo.h` for `DebugInfo`. The implementation is expected to use `priv_storage.h` for common tables, `priv_image.h` for image access, and DWARF/CFI readers where Mach-O sections contain DWARF data.

## Integration points

This is the Darwin counterpart to the ELF reader. Its products integrate with symbol lookup, source-line lookup, stack unwinding, and `DebugInfoFSM` mapping acceptance described in `priv_storage.h`. On newer Darwin versions, `DebugInfo` can indicate memory-loaded debug info, which affects assumptions about missing RW data.

## Risks

- Mach-O load-command and segment layouts differ by architecture and Darwin version, including shared-cache memory images.
- RW-load counting influences when debuginfo is read, so false counts can break delayed loading.
- Mach-O sections may contain DWARF data that still needs correct bias handling when converted into common tables.
- Memory-backed input can omit data available in files, so callers and implementations must tolerate missing sections.

## Test/build signals

Signals include Darwin builds, Mach-O identification from both file descriptors and memory buffers, symbolication and line lookup for Mach-O executables and libraries, stack unwinding with Mach-O DWARF CFI, and correct behavior for shared-cache or memory-loaded images.
