# Research: sources/newlib-cygwin/include/oasys.h

## Purpose

`oasys.h` defines the BFD data structures for the Oasys object and archive format. It covers archive headers, external archive/module tables, record headers, record types, data/symbol/section/end records, relocation bits, and a union large enough to hold any record.

## Important APIs/Data Structures

Archive-level structures include `oasys_archive_header_type`, `oasys_extarchive_header_type`, `oasys_module_table_type`, `oasys_extmodule_table_type_a_type`, and `oasys_extmodule_table_type_b_type`. `oasys_record_enum_type` classifies record types such as end, data, symbol, header, named section, common, debug, section, debug file, module, and local. Record structures include `oasys_record_header_type`, `oasys_data_record_type`, `oasys_header_record_type`, `oasys_symbol_record_type`, `oasys_section_record_type`, and `oasys_end_record_type`. `oasys_record_union_type` overlays all record variants and pads to 256 bytes. Relocation macros define PC-relative, 32-bit, relocation type, and section-bit encodings.

## Control Flow

There are no functions. A reader decodes archive metadata, walks module tables, then reads records by `oasys_record_header_type.type`, dispatching to the matching record structure. Data, symbol, section, and end records use the `relb` byte and relocation macros to interpret address/value fields and relocation semantics.

## Dependencies

The header relies on BFD types such as `file_ptr`, `bfd_byte`, and object reader code for byte conversion and checksum validation. Fixed maximums such as `OASYS_MAX_SEC_COUNT` and 255-byte record sizing shape parser limits.

## Integration Points

This file is the shared format contract for BFD Oasys backend code. It maps raw records to BFD sections, symbols, relocations, module metadata, archive cross-reference lists, and entry-point information.

## Risks

Record payloads are tightly sized; the data record reserves 246 data bytes because the whole record is at most 255 bytes. External and internal archive/module table forms use different field types, so conversion code must not mix them. Relocation bits combine PC-relative, width, type, and section information in one byte, making mask mistakes easy.

## Test/Build Signals

Build signals include successful compilation of the Oasys backend with BFD typedefs. Runtime signals include correct archive table parsing, record checksum/length validation, safe dispatch through record types, relocation-byte decoding, symbol/section creation, and round-trip preservation of module names and entry records.
