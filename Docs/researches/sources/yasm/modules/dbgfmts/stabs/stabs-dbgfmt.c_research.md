# Research: sources/yasm/modules/dbgfmts/stabs/stabs-dbgfmt.c

## Purpose
This file implements the STABS debug-format backend. It emits `.stab` and `.stabstr` sections from the assembled object's sections, labels, and line map.

## Important APIs/Data Structures
Key structures are `stabs_stab_type` for `N_*` STABS record tags, `yasm_dbgfmt_stabs` for the module instance, `stabs_info` for generation state, and `stabs_stab` for one `.stab` entry. The module exports `yasm_stabs_LTX_dbgfmt`. It defines bytecode callbacks `stabs_bc_str_callback` and `stabs_bc_stab_callback` for string-table bytes and fixed-size STABS records.

## Control Flow
Creation/destruction allocate and free the module wrapper. `stabs_dbgfmt_generate` validates x86 support, obtains or creates `.stab` and `.stabstr`, emits an initial pseudo-stab and source-file `N_SO`, traverses sections, and fills the pseudo-stab with string-table size and record count. Section traversal resets the current function base, scans bytecodes, emits `N_FUN` records for plausible function labels, and emits `N_SLINE` records when line numbers change. Serialization writes little-endian STABS fields and either relocates a symbol value, writes a bytecode-relative offset, or writes a literal value.

## Dependencies
The implementation depends on Yasm core APIs for objects, sections, bytecodes, symbols, line maps, error/warning propagation, expressions, memory allocation, and endian-writing macros. It currently only generates output when `yasm_arch_keyword(object->arch)` is `x86`.

## Integration Points
It plugs into the debug-format module table as keyword `stabs`. It is built by the STABS CMake/Automake fragments and covered by the STABS ELF test. It also depends on object formats correctly emitting generated `.stab` and `.stabstr` sections and honoring relocations requested from `stabs_bc_stab_tobytes`.

## Risks
Function detection is heuristic: labels containing `.` or `$` are ignored, and the first simple label on a bytecode becomes a function. Serialization is explicitly little-endian and comments note that endian awareness is incomplete. User-defined `.stab` or `.stabstr` sections can conflict with generated ones. Record count is capped into a 16-bit descriptor with warning behavior above 65535.

## Test/Build Signals
Expected signals are successful compilation of `stabs-dbgfmt.c` and successful assembly of the `stabs-elf.asm` fixture with `-f elf -g stabs`, matching expected object bytes.
