# Research: sources/newlib-cygwin/include/hp-symtab.h

## Purpose

`hp-symtab.h` documents and declares the reverse-engineered HP SOM debug-symbol layout used by GDB/BFD readers for HP C, HP ANSI C++, and HP FORTRAN 90 debug information. It describes the `$DEBUG$` subspaces such as `$GNTT$`, `$LNTT$`, `$SLT$`, `$VT$`, `$XT$`, optimized-code line tables, PXDB headers, and quick lookup tables.

## Important APIs/Data Structures

The central types are `dnttpointer`, `sltpointer`, `ltpointer`, `ctxtpointer`, and `vtpointer`, which encode cross-table references and nil values such as `DNTTNIL`, `SLTNIL`, `LTNIL`, and `CTXTNIL`. `enum hp_language`, `enum hp_type`, and `enum dntt_entry_type` classify source languages, primitive types, and DNTT record kinds. The many `struct dntt_type_*` records model source files, modules, functions, scopes, parameters, variables, constants, types, arrays, classes, templates, inheritance, friends, DOC functions, and generic/block entries, while `union dnttentry` overlays them. Source-line data uses `enum slttype`, `struct slt_normal`, `struct slt_special`, `struct slt_assist`, and `union sltentry`. Optimized-code line tables use `dst_ln_escape1_t`, `dst_ln_escape2_t`, `dst_ln_entry_t`, and context byte structs. PXDB integration uses `PXDB_header`, `XDB_header`, `DOC_info_PXDB_header`, `DOC_info_header`, `GenericDebugHeader`, and quick descriptors such as `quick_procedure_entry`, `quick_file_entry`, `quick_module_entry`, `quick_class_entry`, `quick_alias_entry`, and `quick_obj_ID_entry`.

## Control Flow

This header has no executable flow, but it defines the traversal model used by readers. A debugger starts from a debug header to find subspace lengths or PXDB quick-table counts, uses DNTT entries to discover compilation units, functions, scopes, variables, and types, follows DNTT and VT indices for names and type references, then uses SLT or `$LINES$ records to map addresses back to source locations. PXDB quick tables provide an alternate path by address or index into the full LNTT/GNTT entries.

## Dependencies

The structures assume BFD/GDB scalar types such as `CORE_ADDR` and object-format concepts from HP SOM. Bitfield layout, word-sized table entries, and pointer-size-sensitive address fields must match the compiler and target ABI used by the reader. The file is self-contained as a declaration header but relies on consumers to provide byte swapping, section lookup, and safe table bounds checks.

## Integration Points

Consumers integrate this header when parsing HP debug sections in SOM objects and executables. It bridges raw `$DEBUG$ subspaces to debugger symbol tables, line tables, optimized-code context information, and PXDB acceleration tables. The comments explicitly point to HP symbol reading code such as `hp_get_header` and `hp-psymtab-read.c` style logic for distinguishing ambiguous header forms.

## Risks

Many fields are packed bitfields with fixed-width comments, so host compiler bitfield layout and target endianness are critical. Several header variants are not self-describing, making version and DOC/PXDB detection fragile. `dst_ln_entry_t` has a warning that the compiler may size it as two bytes despite one-byte data, so treating line streams as normal arrays can corrupt parsing. Nil indices use `-1`, while many other fields are unsigned offsets, so signedness mistakes can produce out-of-bounds table walks.

## Test/Build Signals

Build signals are successful compilation of HP SOM debug readers on targets that define the required address and BFD types. Runtime signals include correct recognition of old XDB, PXDB, DOC, and DOC+PXDB headers, valid DNTT kind dispatch, stable VT string extraction, address-to-line mapping through SLT and `$LINES$ records, and quick-table lookups that resolve to the same symbols as full table scans.
