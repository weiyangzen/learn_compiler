# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsInstrInfo.td

Source group: `group-006536-1aeb971ac8bd`
Grouped report: `Docs/researches/groups/group-006536-1aeb971ac8bd_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsInstrInfo.td`
Purpose: Main MIPS instruction-definition hub. It declares custom SelectionDAG nodes, predicates, operand/parser classes, reusable instruction templates, concrete integer/system/branch instructions, pseudo-instructions, aliases, generic isel patterns, and then includes the specialized FPU/MIPS64/MIPS16/MSA/microMIPS subfiles.

Important symbols/configuration:
- Custom DAG nodes for calls, tail calls, hi/lo relocations, sync, bitfield ops, load-left/right, multiply/divide/accumulator ops, EH return.
- Broad predicate set mirrors `MipsSubtarget` features: ISA levels, ABI width, microMIPS/MIPS16 mode, ASE presence, PIC mode, hazard mode, endianness, R5900, virtualization, GINV, op fusion.
- ISA/adjective helper classes: `GPR_32`, `GPR_64`, `ISA_MIPS1`, `ISA_MIPS32R2_NOT_32R6_64R6`, `ASE_*`, `ABI_*`, etc.
- Extensive operand and asm-parser hierarchy for immediates, memory operands, scaled offsets, branch/jump targets, inverted immediates, pointer registers.
- Core instruction templates: `ArithLogicR/I`, `Load/Store`, `CBranch*`, `Jump*`, `MultDivPseudo`, `ExtBase`, `InsBase`, atomic pseudo classes, etc.
- Concrete instruction inventory shown here covers base MIPS integer ALU, shifts/rotates, loads/stores, branches/jumps/calls/tailcalls, syscalls/traps, LL/SC, hi/lo operations, hazard barriers, TLB/cache ops, virtualization ops, many assembler macros, aliases, and base patterns.
- Includes at the end pull in major extension files, especially `MipsInstrFPU.td`.

Dependencies/integration:
- Depends directly on `MipsInstrFormats.td` for encoding classes and on generated compiler support via `include "MipsInstrCompiler.td"`.
- Supplies the opcode/property universe consumed later by `MipsInstrInfo.cpp` and other backend passes.
- Acts as the assembly/parser contract through `AsmOperandClass`, `Operand`, `DecoderMethod`, `EncoderMethod`, and `InstAlias` definitions.

Risks:
- This file is a dense mix of encoding selection, semantic patterns, parser behavior, pseudo-expansions, and feature gating; regressions can appear in codegen, asm parsing, disassembly, or hazard handling from one edit.
- Predicate combinations are highly subtractive (`NotMips32r6`, `NotInMicroMips`, `NotR5900`, etc.); missing one can wrongly expose instructions across ISA modes.
- Some operand/parser classes are easy to misuse because “relaxed” and offset/normalized forms intentionally overlap for diagnostics and alias support.
- Pseudo/macros often rely on C++ expansion hooks or post-RA lowering; the table itself does not guarantee the expansion path is safe.

Study notes:
- The file is most readable in layers: custom DAG nodes → predicates → operand classes → reusable instruction classes → concrete defs → aliases/patterns → includes.
- For backend behavior, focus on how properties like `isCTI`, `hasDelaySlot`, `mayLoad`, `DecoderMethod`, `BaseOpcode`, and predicate lists are attached.
- The final include list defines the true scope: this file is the root composition unit for standard MIPS, and `MipsInstrFPU.td` is only one slice of it.
