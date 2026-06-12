# Research: sources/nasm/output/stabs.h

## Purpose
`stabs.h` defines STABS debug-symbol offsets and type constants for NASM output code that emits or interprets STABS-style debug records.

## Important APIs/Data Structures
The main data are enums `stab_offsets`, `stab_types`, and `stab_source_file`. `stab_offsets` defines byte offsets and total size for a stab entry. `stab_types` lists standard non-stab and stab symbol type codes such as `N_UNDF`, `N_EXT`, `N_FUN`, `N_SO`, `N_SLINE`, `N_LSYM`, and lexical block markers. `stab_source_file` encodes source-language IDs.

## Control Flow
The header has no runtime control flow. Including code uses the offsets and type constants while serializing or classifying debug records.

## Dependencies
It includes NASM character, compiler, library, and core headers: `nctype.h`, `compiler.h`, `nasmlib.h`, and `nasm.h`.

## Integration Points
Output backends that support STABS use these constants to write symbol table entries, source-file records, line-number records, function records, and language markers. The offset enum provides a shared layout contract for the serialized 12-byte stab entry.

## Risks
The enum values are ABI-like constants. Changing them breaks debugger compatibility. Several constants are historical/vendor-specific aliases, so deduplicating or renaming them can lose coverage for old object consumers.

## Test/Build Signals
Signals include successful builds of STABS-enabled output formats, generated objects whose STABS entries have the expected 12-byte layout, and debugger/tool parsing of source-file, function, line, and local-symbol records.
