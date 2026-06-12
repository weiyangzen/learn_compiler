# Research: sources/valgrind/none/tests/s390x/disasm-test/objdump.c

## Purpose
This file reads and parses `objdump -d` output for generated s390x test objects. It extracts only the instruction lines between marker instructions inside the generated `main` function.

## Important APIs/Data Structures
`read_objdump(const char *file)` returns an `objdump_file` containing modified file text and an array of `objdump_line` entries. Each line records address, instruction length, raw instruction bytes, and disassembled text. Helpers `get_nibble()`, `get_byte()`, and `io_error()` support parsing and diagnostics. `release_objdump()` frees the parsed representation.

## Control Flow
`read_objdump()` opens the dump, slurps it into memory, replaces newlines with NUL bytes, finds `<main>:`, then scans instruction lines. It toggles collection after the first `MARK` disassembly and stops at the second. Instruction length is derived from the top bits of the first byte, and up to six instruction bytes plus one zero peek byte are stored.

## Dependencies
It depends on standard C file/string/ctype APIs, `main.h` for `mallock()` and `error()`, and `objdump.h` for `MARK`, `FUNCTION`, and data structures.

## Integration Points
The parsed objdump data feeds the verification layer, which can compare objdump's disassembly and VEX/specification-exception behavior for generated instruction bytes.

## Risks
The parser assumes GNU objdump formatting, hexadecimal byte columns separated by spaces, and a visible marker mnemonic. It mutates the file buffer in place. If the marker is absent, it reports an invalid dump and returns `NULL`.

## Test/Build Signals
Successful parsing yields `objdump_file::num_lines` entries for the generated instruction region. Parse failures appear as `error()` messages about I/O, invalid nibbles, empty files, or invalid objdump content.
