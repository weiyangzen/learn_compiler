# Research: sources/nasm/misc/omfdump.c

## Purpose
Standalone utility to dump Intel/Microsoft OMF object records in a readable form, including names, segments, groups, fixups, publics, externals, comments, and raw hex.

## Important APIs/Data Structures
Defines `segdef_t`, `grpdef_t`, `struct collection`, record name tables, and `dump_func` dispatch tables. Helpers include `get_index`, `get_16`, `get_32`, `hexdump_data`, `add_collection`, and record-specific dumpers.

## Control Flow
`main` opens each argument and calls `dump_omf`. The file is read into memory, records are walked by type/length/checksum, and dispatch uses `dump_type`; parsed LNAMES/SEGDEF/GRPDEF/EXTDEF data populates collections that later records resolve to names.

## Dependencies
Includes NASM `compiler.h` and `bytesex.h`, plus C library I/O, allocation, and `ctype`. It assumes little-endian unaligned access for record length.

## Integration Points
Built by `misc/Makefile.in` as `omfdump`. Useful for validating NASM OMF backend output and debugging legacy object files.

## Risks
Some parsing bounds checks are best-effort; malformed records can still drive pointer advancement into truncated data paths. Collections allocate names and segment/group records without full cleanup before process exit.

## Test/Build Signals
Build signal is successful compilation of `omfdump`. Runtime checks include valid checksum reporting and meaningful dumps for NASM-generated OMF files.
