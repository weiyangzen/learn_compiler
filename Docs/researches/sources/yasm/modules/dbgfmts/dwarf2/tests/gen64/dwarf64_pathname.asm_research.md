# Research: sources/yasm/modules/dbgfmts/dwarf2/tests/gen64/dwarf64_pathname.asm

## Purpose
`dwarf64_pathname.asm` is a 64-bit ELF/DWARF2 generated-line test focused on source pathname handling from `%line` directives.

## Important APIs/data structures
The assembly uses `[bits 64]`, `[section .text]`, `[default rel]`, `%line` directives, `_start`, and `main`. The key debug input is the line map produced by `%line 1+0 ./some_filename` and `%line 2+0 some_filename`.

## Control flow
The code emits a small Linux x86-64 entry sequence that calls `main`, exits via syscall 60, and has `main` set up a stack frame and adjust `rsp`. The `%line` directives change the source pathname seen by generated DWARF line info before the instruction ranges.

## Dependencies
It depends on 64-bit ELF assembly mode and the DWARF2 debug generator invoked by the gen64 test script. No explicit `.file` or `.loc` directives are used; line info is derived from the assembler line map.

## Integration points
This test exercises `yasm_linemap_traverse_filenames()`, `dwarf2_dbgfmt_add_file()`, path splitting, filename-table output in `.debug_line`, and automatic line sequence generation for code sections.

## Risks
Relative path normalization is subtle: `./some_filename` and `some_filename` may have different directory components but should produce stable table output expected by the fixture. Host path handling differences could affect generated line metadata.

## Test/build signals
The gen64 test script assembles this file with `-f elf64 -g dwarf2` and compares the generated object to `dwarf64_pathname.hex`.
