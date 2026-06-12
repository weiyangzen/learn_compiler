# Research: sources/yasm/tools/xdf/xdfdump.c

## Purpose
`xdfdump.c` is a standalone diagnostic tool that reads an XDF object file and prints file headers, section data, relocations, and symbols.

## Important APIs/Data Structures
- `print_file_header()` prints `FILE_HEADER` fields.
- `read_syment()` reads a symbol entry field by field.
- `get_syment_name()`, `get_sym_name()`, and `get_sect_name()` resolve names through the symbol/string tables.
- `print_symbol()`, `print_reloc()`, and `print_section()` format decoded records.
- `main()` validates magic, computes symbol-table offset, iterates sections, then iterates symbols.

## Control Flow
The tool opens one input file, reads the fixed file header, checks `XDF_MAGIC`, computes `symtab_off`, reads each section header field by field and prints section details, then reads each symbol and prints it.

## Dependencies
It depends on `xdf.h`, standard C file I/O, and the XDF file layout. It assumes host byte order matches file byte order.

## Integration Points
This tool is an inspection companion for the XDF object format. It depends on the same record sizes and flags used by the assembler/object writer.

## Risks
`get_syment_name()` reads 256 bytes regardless of actual string length or file bounds. Relocations are read with `fread(&relocent, sizeof(relocent), 1, f)`, which risks struct padding mismatch despite the explicit format. `print_symbol()` is called with `secttab_off` as `sizeof(FILE_HEADER)`, which may differ from `FILE_HEADER_SIZE` on unusual ABIs.

## Test/Build Signals
Build the tool and run it on known-good XDF files containing BSS/non-BSS sections, all section flag combinations, WRT and non-WRT relocations, extern/global/EQU symbols, and malformed magic.
