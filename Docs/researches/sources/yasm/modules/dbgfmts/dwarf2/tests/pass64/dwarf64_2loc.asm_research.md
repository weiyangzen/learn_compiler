# Research: sources/yasm/modules/dbgfmts/dwarf2/tests/pass64/dwarf64_2loc.asm

## Purpose
`dwarf64_2loc.asm` tests 64-bit DWARF2 behavior when two `.loc` directives apply before the same instruction address.

## Important APIs/data structures
The file uses `.file 1 "dwarf64_2loc.c"`, a `.text` section, two consecutive `.loc` directives for lines 1 and 2, one `xorq %rax, %rax` instruction, and a non-empty `.debug_info` section containing one byte.

## Control flow
There is one emitted code instruction. The two `.loc` directives are adjacent and therefore resolve to the same following bytecode offset. The explicit `.debug_info` section prevents full synthetic debug-info generation.

## Dependencies
The file depends on GAS parser mode, 64-bit ELF output, DWARF2 `.loc` parsing, and section handling.

## Integration points
This test reaches the `dwarf2_dbgfmt_finalize_locs()` and `dwarf2_dbgfmt_gen_line_op()` path where multiple locations map to one address. The implementation comment says the last location for the same address should be used.

## Risks
If duplicate-offset `.loc` handling changes, the generated line matrix may report line 1 instead of line 2, or emit an extra matrix row. The explicit `.debug_info` byte also tests that the generator recognizes a non-empty user section and avoids replacing it.

## Test/build signals
The pass64 test script assembles this file with `-f elf64 -p gas -g dwarf2` and compares output with `dwarf64_2loc.hex`.
