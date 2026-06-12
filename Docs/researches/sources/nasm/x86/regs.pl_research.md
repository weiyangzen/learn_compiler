# Research: sources/nasm/x86/regs.pl

## Purpose
This Perl generator reads `regs.dat` and emits register enums, name arrays, flag arrays, value arrays, and disassembly register lookup tables.

## Important APIs/Data Structures
Important globals include `%regs`, `%regvals`, `%disclass`, `%regmasks`, `$distablesz`, and `$nline`. Functions are `toint` for decimal/octal conversion and `process_line` for parsing register rows and register ranges.

## Control Flow
The script takes an output format and input file path. It reads non-comment lines, parses register name/class/disassembly classes/x86 register number/optional mask, expands dashed ranges like numbered register sequences, fills class maps, and then emits the requested format: `h`, `c`, `fc`, `vc`, `dc`, or `dh`.

## Dependencies
It depends on the `regs.dat` row grammar, core Perl, and generated C headers such as `tables.h`, `nasm.h`, `regs.h`, and `regdis.h`. The disassembly table size is fixed at 32 and must remain a power of two.

## Integration Points
Generated outputs define `enum reg_enum`, `REG_NUM_*` constants, `nasm_reg_names`, `nasm_reg_flags`, `nasm_regvals`, and `nasm_rd_*` tables. These feed parser expression registers, operand matching, and disassembly naming.

## Risks
Register ordering is sorted by name, so any consumer assuming input order would be wrong. The optional mask must be consistent per disassembly class or generation dies. New registers with numeric values >= 32 require increasing `$distablesz`.

## Test/Build Signals
Generation should succeed for all output formats, produced C should compile, and register/disassembler tests should verify new register classes and aliases.
