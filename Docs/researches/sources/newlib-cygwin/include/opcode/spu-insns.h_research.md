# Research: sources/newlib-cygwin/include/opcode/spu-insns.h

## Purpose

`spu-insns.h` is the declarative SPU opcode table used by consumers that define `APUOP` and `APUOPFB` before inclusion. It describes SPU instructions by tag, instruction format, opcode, mnemonic, assembly operand format, register dependency mask, execution pipe, and a short semantic comment. The file is intentionally not a normal guarded header: it is a macro expansion source that can generate enums, opcode arrays, disassembler tables, or other derived metadata depending on the including context.

## Important APIs/Data Structures

The primary interface is the sequence of `APUOP(...)` and `APUOPFB(...)` records. Each normal record has the shape `APUOP(TAG, FORMAT, OPCODE, MNEMONIC, ASMFORMAT, DEP, PIPE)`. Feature-bit records add an `FB` field and are used for branch/interrupt variants and related feature-specific encodings. The helper macros `_A0` through `_A4` build small operand-format arrays where the first value is the argument count.

The records refer to instruction formats such as `RRR`, `RI7`, `RI8`, `RI10`, `RI16`, `RI18`, `RR`, `LBT`, and `LBTI`; operand descriptors such as `A_T`, `A_A`, `A_B`, `A_C`, `A_S18`, `A_R18`, and `A_U7`; and pipeline identifiers such as `BR`, `LS`, `SHUF`, `SPR`, `FX2`, `FX3`, `FXB`, `FP6`, `FP7`, and `FPD`. These identifiers are not defined here, so this file is purely tabular input to a larger SPU opcode framework.

## Control Flow

There is no runtime control flow. Compile-time control flow is driven by inclusion: the includer defines `APUOP` and `APUOPFB`, then includes this file so each row expands into code or data. The file starts with detailed documentation of SPU instruction bit layouts, assembly-format conventions, dependency encoding, and execution-pipe categories. After the table, it undefines `_A0` through `_A4`, keeping the local operand-array helper macros from leaking into the includer.

## Dependencies

The table depends on external definitions for instruction format enums, argument-format enums, instruction tags, and pipeline constants. `spu.h` is one direct consumer: it defines `APUOP` and `APUOPFB` to generate the `enum spu_insns` members by including this file. Other likely consumers define those macros differently to generate opcode tables. The table assumes the SPU instruction bit layout documented in the header comments, including reversed `RC`/`RT` naming for RRR assembly consistency.

## Integration Points

This file integrates with the SPU assembler/disassembler path by being the single source of mnemonic-to-encoding metadata. It includes base instructions, pseudo or alternate forms such as `stop`/`stop2`, `iret`/`iret2`, `nop`/`nop2`, system-call pseudo support, feature-bit branch forms, AS-manual synonyms, and later double-float additions. Any consumer that iterates opcode definitions must handle duplicate mnemonics, duplicate opcodes with different operand counts, and feature-bit variants.

## Risks

Because the file is macro-expanded, adding a row can break every includer if the argument count or field type does not match the expected macro definition. Duplicate mnemonics and duplicate opcodes are intentional, so naive lookup code may choose the wrong form if it assumes uniqueness. The dependency field is written as an unquoted digit sequence such as `00113`; consumers must treat it according to their expected representation and avoid losing leading semantic positions. The file also has no include guard by design, so accidental direct inclusion without defining `APUOP`/`APUOPFB` is a compile-time failure.

## Test/Build Signals

Useful build signals are successful compilation of any SPU opcode consumer that includes this file with both `APUOP` and `APUOPFB` defined. Functional signals include assembler round trips for multiple instruction classes: branch forms, load/store displacement forms, RRR arithmetic forms, feature-bit branch variants, and synonyms such as `lr`, `biht`, `bit`, and `bif`. Tests should also exercise instructions with alternate operand counts, because these reveal ordering and lookup risks in opcode-table consumers.
