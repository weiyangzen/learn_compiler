# Research: sources/yasm/modules/dbgfmts/codeview/cv-dbgfmt.h

## Purpose
`cv-dbgfmt.h` declares shared CodeView debug-format state and internal helper APIs used by the CodeView implementation files.

## Important APIs/Data Structures
- `cv_filename` stores the original filename, absolute pathname, CodeView string-table offset, source-info-table offset, and MD5 digest.
- `yasm_dbgfmt_cv` extends `yasm_dbgfmt_base` with a dynamic `cv_filename` table and CodeView version.
- `yasm_cv__append_bc()` appends a bytecode to a section and returns the previous bytecode.
- `yasm_cv__generate_symline()` creates CodeView symbol and line-number debug data.
- `yasm_cv__generate_type()` creates CodeView type debug data.

## Control Flow
The header defines no direct control flow. It establishes shared ownership and call contracts: `cv-dbgfmt.c` allocates `yasm_dbgfmt_cv`, `cv-symline.c` fills filename and symbol/line data, and the type generator emits type information.

## Dependencies
The header assumes libyasm types such as `yasm_dbgfmt_base`, `yasm_bytecode`, `yasm_section`, `yasm_object`, `yasm_linemap`, and `yasm_errwarns` are visible through including translation units.

## Integration Points
All CodeView implementation files include this header to share the debug-format state. The module descriptor in `cv-dbgfmt.c` exposes the public debug-format entry point, while internal generators use these declarations to cooperate on filename metadata and section bytecode layout.

## Risks
- `cv_filename` stores both source name and absolute path as owned `char *` values; all allocation paths must match the destructor in `cv-dbgfmt.c`.
- Offsets are stored as `unsigned long`, so very large debug sections may require scrutiny on unusual platforms.
- The header does not include libyasm headers directly, so include order matters.

## Test/Build Signals
Compilation of all CodeView sources is the main build signal. Runtime debug-format tests should verify filename strings, MD5 digests, file-info offsets, and type/symbol section generation agree across translation units.
