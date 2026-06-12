# Research: sources/nasm/x86/insns.pl

## Purpose
This Perl generator parses `insns.dat` and emits NASM x86 instruction tables, bytecode arrays, disassembler lookup tables, opcode enums, instruction names, and instruction-flag helper files.

## Important APIs/Data Structures
Key globals include `@vex_class`, `@map_count`, `@distable`, `%disasm_prefixes`, `@bytecode_count`, `@bytecode_list`, `%aname`, `%k_opcodes`, and `@big`. Major functions include `startseq`, `relaxed_forms`, `conditional_forms`, `apx_evex_forms`, `format_insn`, `decodify`, `byte_code_compile`, `codesubst`, `show_bytecodes`, and `count_bytecodes`.

## Control Flow
The script parses options `-a`, `-b`, `-d`, `-i`, `-n`, `-fh`, and `-fc`, then reads the input instruction file line by line. Each instruction is expanded through relaxed operand forms, condition-code forms, and APX EVEX forms. Valid patterns are formatted into `itemplate` data, bytecodes are deduplicated by suffix sharing, disassembler roots are populated from starting opcode sequences, and the selected output file is written.

## Dependencies
It requires `x86/insns-iflags.ph` for flag parsing/printing and implied flags. It depends on the bytecode contract in `x86/bytecode.txt`, tuple definitions embedded in the script, and C structures declared by NASM headers such as `insns.h` and `tables.h`.

## Integration Points
Build generation invokes this script to produce files such as `insnsb.c`, instruction arrays, `ndisasm` tables, opcode enums, and names tables. Its output feeds both assembly matching and disassembly matching.

## Risks
This is a central generator with many encoded invariants: operand position letters must match bytecode generation, VEX/EVEX/REX2 map handling must align with consumers, and relaxed-form expansion mutates flags and operand numbering. The scanned source shows a likely typo in an EVEX validation loop using `$inv` instead of `$bad`, which could affect error reporting if that path is reached. There is also duplicated output text in the `-i` branch.

## Test/Build Signals
Strong signals are a full table regeneration, successful C compilation of generated outputs, and assembler/disassembler regression tests for legacy, VEX, EVEX, REX2, conditional, APX, and relaxed operand forms. The script prints `Reading insns.dat...`, `Writing ...`, and `Done: N instructions` during normal generation.
