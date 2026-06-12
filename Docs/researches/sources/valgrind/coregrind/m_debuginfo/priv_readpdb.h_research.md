# Research: sources/valgrind/coregrind/m_debuginfo/priv_readpdb.h

## Purpose

`priv_readpdb.h` declares support for reading Microsoft PDB-format debug information, primarily for Windows PE binaries used under Valgrind-supported host operating systems such as Linux, Darwin, Solaris, and FreeBSD.

## Important APIs/data structures

- `ML_(read_pdb_debug_info)` reads a PDB image into a `DebugInfo`, using the PE object's actual VMA, object bias, PDB image bytes, PDB name, and PDB modification time.
- `ML_(find_name_of_pdb_file)` extracts the embedded PDB filename from a PE file and returns an allocated string that callers free with `ML_(dinfo_free)`.
- The header is guarded by host-OS macros and only exposes declarations for supported non-Windows Valgrind hosts.
- `DebugInfo` is the common destination for PDB-derived symbols, line records, FPO data, and related metadata.

## Control flow

PE-reading code locates or loads a PDB image, optionally discovers its name from the PE file, and calls `ML_(read_pdb_debug_info)`. The reader validates the PDB and translates its streams into Valgrind's format-neutral tables. The return value indicates success or any kind of failure.

## Dependencies

This header includes `pub_core_basics.h` for `Addr` and size/time types and `pub_core_debuginfo.h` for `DebugInfo`. The implementation integrates with `priv_storage.h`, especially `FPO_DATA`, symbol, and line-location storage. It also uses debuginfo allocation for returned PDB filename strings.

## Integration points

The PDB reader complements ELF and Mach-O readers for PE/PDB debug data. Its FPO records integrate with `ML_(search_one_fpotab)` and Windows stack unwinding support. PDB-derived symbols and line rows use the same `DebugInfo` lookup tables consumed by public debuginfo APIs.

## Risks

- The interface takes raw `void*` PDB image bytes and length; robust bounds checking is required in the implementation.
- PDB formats and CodeView stream variants are complex, versioned, and often compiler-specific.
- Object AVMA and bias must match the associated PE image or source locations and frame data will not align with runtime addresses.
- Conditional compilation means build coverage can vary across host OSes.

## Test/build signals

Signals include host builds where the header is enabled, Wine/PE symbolication tests, PDB filename discovery from PE files, successful line lookup from loaded PDBs, and stack unwinding through MSVC FPO metadata where available. Negative tests should include missing, mismatched, stale, and truncated PDB images.
