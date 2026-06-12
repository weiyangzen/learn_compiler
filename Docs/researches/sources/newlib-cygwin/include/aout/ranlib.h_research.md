# Research: sources/newlib-cygwin/include/aout/ranlib.h

## Purpose
This header defines the archive symbol-index member format traditionally produced by `ranlib` for BSD-style archives. It describes how `__.SYMDEF` maps symbol names to archive member offsets.

## Important APIs/Data Structures
`RANLIBMAG` is the archive member name for the index, and `RANLIBSKEW` is a creation-time offset. `struct symdef` contains a union `s` that is either a string-table offset on disk or a symbol name pointer in memory, plus `file_offset`, which points to the archive member header for the object containing the symbol. Compatibility macros alias BSD names: `ranlib`, `ran_un`, `ran_strx`, `ran_name`, and `ran_off`.

## Control Flow
There is no executable logic. Consumers read the `__.SYMDEF` member as a byte count for the symdef table, a sequence of `struct symdef` records, then a byte count for concatenated null-terminated symbol names.

## Dependencies
This header conceptually depends on archive member headers from `ar.h`, because `file_offset` points to a `struct ar_hdr` position. It assumes longword-sized table counts and offsets matching the archive format implementation.

## Integration Points
The file integrates archive readers, `ranlib` index writers, and linkers that accelerate archive symbol lookup. The compatibility macros allow code written for BSD `struct ranlib` names to use this GNU `struct symdef` definition.

## Risks
Pointer-sized in-memory names and on-disk integer offsets share a union, so code must know whether a record is in serialized or expanded form. Archive offsets point to member headers rather than payloads, and misinterpreting that detail shifts object reads. Endianness and longword size must be handled by the surrounding archive code.

## Test/Build Signals
Tests should create an archive with multiple symbols, verify the `__.SYMDEF` member layout, and confirm that lookups seek to the correct member header offsets. Compatibility code should compile using both `symdef` and `ranlib` field names.
