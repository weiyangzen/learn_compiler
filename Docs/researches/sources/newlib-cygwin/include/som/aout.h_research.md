# Research: sources/newlib-cygwin/include/som/aout.h

## Purpose
Defines external HP-UX SOM/a.out file-format records for BFD, including file headers, auxiliary headers, spaces, subspaces, compilation units, and symbol dictionary records.

## Important APIs/Data Structures
Key structures are `som_external_header`, `som_external_aux_id`, `som_external_exec_auxhdr`, `som_external_space_dictionary_record`, `som_external_subspace_dictionary_record`, `som_external_compilation_unit`, and `som_external_symbol_dictionary_record`. Macros define magic values, version IDs, auxiliary flags, space/subspace flags, and symbol type/scope bit fields.

## Control Flow
There is no code execution. BFD SOM readers parse byte arrays into host integers, use offsets/counts from `som_external_header`, then walk auxiliary, space, subspace, symbol, fixup, and string tables.

## Dependencies
Includes `clock.h` for `som_external_clock`. The comments note SOM bit numbering and big-endian assumptions for HPPA.

## Integration Points
Used by BFD SOM backend code to read and write SOM object and executable files. It connects file magic, header offsets, and table record layouts to linker and object inspection code.

## Risks
All multibyte fields are byte arrays and require explicit endian conversion. Flag masks use high-bit values, so signed integer promotion must be avoided. A typo-like macro `SOM_SYMBOL_XLEAT_MASK` may need compatibility preservation.

## Test/Build Signals
SOM fixture tests should validate magic detection, offset/count table walking, symbol flag extraction, and round-trip writing on big-endian-compatible data.
