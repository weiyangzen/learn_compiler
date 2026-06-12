# Research: sources/nasm/include/nasm.h

## Purpose
`nasm.h` is the main inter-module interface for the assembler. It defines shared token, expression, operand, instruction, output-format, debug-format, prefix, EVEX, optimization, pass, and global option contracts.

## Important APIs/Data Structures
- Global program/build state: `_progname`, `official_compile_time`, `reproducible`, `location`, `globl`, pass state, input/output names, and selected `ofmt`/`dfmt`.
- Core enums and structs: `out_type`, `out_flags`, `location`, `out_data`, `token_type`, `token_flags`, `tokenval`, `expr`, `operand`, `extop`, `ea_data`, `insn`, `ofmt`, `dfmt`, pragma and limit structures.
- Prefix and encoding constants: `REX_*`, EVEX bitfields, `enum prefixes`, `enum prefix_pos`, `enum ttypes`, vector lengths, decorator flags, type tokens, and byte sizes.
- Function contracts for preprocessing, expression analysis, string transforms, limits, segment switching, and global reset.

## Control Flow
This header mostly defines contracts. Inline helpers expose current pass classification, timestamp reproducibility behavior, identifier skipping, broadcast-size conversion, and pass-name lookup.

## Dependencies
It includes many NASM headers: `compiler.h`, `nasmlib.h`, `nctype.h`, `strlist.h`, `preproc.h`, `macros.h`, `insnsi.h`, `directiv.h`, `labels.h`, `opflags.h`, `regs.h`, `x86const.h`, `srcfile.h`, and `error.h`.

## Integration Points
Nearly every assembler and disassembler module includes this header directly or transitively. In this work item, `disasm.c` uses `insn`, `operand`, prefix positions, EVEX decorators, REX flags, tuple types, and register enums; `ndisasm.c` uses global defaults and feature flags.

## Risks
This is a high-blast-radius header: changing it affects generated tables, parser, evaluator, assembler, output backends, debug formats, and disassembler. Many enum orders are documented as needing to match generated tables or source arrays. Struct layout changes can break callbacks and table initializers.

## Test/Build Signals
Only a full NASM build and broad assembler/disassembler test suite can validate this header. Targeted tests should include preprocessing, expression evaluation, instruction assembly/disassembly, output-format callbacks, debug-format callbacks, pass convergence, and EVEX decorator handling.
