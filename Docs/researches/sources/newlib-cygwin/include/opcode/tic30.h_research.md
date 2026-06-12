# Research: sources/newlib-cygwin/include/opcode/tic30.h

## Purpose

`tic30.h` defines opcode, register, indirect-addressing, operand-class, and parallel-instruction metadata for the TI TMS320C30 target. A comment notes that the opcode table should live in an opcode C file rather than this header, but the current file is the table-bearing interface used by assembler/disassembler code.

## Important APIs/Data Structures

`struct _register`/`reg` records register names, opcode numbers, and register class codes. `tic30_regtab[]` lists lowercase and uppercase spellings for `r0`-`r7`, `ar0`-`ar7`, `dp`, and other control registers, with `tic30_regtab_end` providing an end pointer.

The indirect-addressing model uses constants such as `PreDisp_Add`, `PostIR0_Add_Mod`, and `IndirectOnly`, plus `ind_addr_type` records containing syntax, modification field, and displacement requirement. `tic30_indaddr_tab[]` lists forms such as `*+ar`, `*ar++()`, `*+ar(ir0)`, and `*ar++(ir0)b`.

Operand classes are bit masks: register classes (`Rn`, `ARn`, `DPReg`, `OtherReg`), addressing/immediate classes (`Direct`, `Indirect`, `Imm16`, `Imm24`, `Abs24`, `Disp`), and composite masks such as `GAddr1`, `GAddr2`, `TAddr1`, `TAddr2`, `Reg`, and `AllReg`.

`insn_template` describes normal instructions with name, operand count, base opcode, opcode modifier flags (`AddressMode`, `PCRel`, `StackOp`/`Rotate`), operand type masks, and immediate type (`Imm_None`, `Imm_Float`, `Imm_SInt`, `Imm_UInt`). `tic30_optab[]` is the normal instruction table. `partemplate` and `tic30_paroptab[]` describe parallel forms, including operand counts for each side and an `oporder` selector such as `OO_4op1` or `OO_PField`.

## Control Flow

There is no function control flow in the header. Consumers search `tic30_regtab[]` for register tokens, `tic30_indaddr_tab[]` for indirect syntax, `tic30_optab[]` for normal mnemonics, and `tic30_paroptab[]` for parallel instruction mnemonics. Encoding control is data-driven: operand masks select allowed operand kinds, `opcode_modifier` determines how parsed operands affect final opcode bits, and `imm_arg_type` tells immediate parsing how to interpret numeric literals.

## Dependencies

The file depends on external assembler/disassembler logic that understands operand masks, address-mode modifiers, immediate encodings, and parallel `oporder` values. It uses only local type definitions and macros, and it has an include guard `_TMS320_H_`. The static tables are internal to each translation unit that includes the header.

## Integration Points

The normal table integrates source mnemonics such as arithmetic, loads/stores, branches, calls, traps, stack operations, low-power instructions, and conditional variants with the C30 encoder. The parallel table integrates compound `q_*` operations for dual instruction forms. End pointers (`tic30_regtab_end`, `tic30_indaddrtab_end`, `tic30_optab_end`, and `tic30_paroptab_end`) support range-based iteration without scanning sentinel entries.

## Risks

The table is large and static in a header, so including it from multiple translation units duplicates data. Operand-type macros rely on C operator precedence; composite definitions such as `GAddr2 GAddr1 | AllReg` work in bitwise contexts but require care if reused in expressions. Many entries have aliases or condition variants with shared base opcodes, so lookup order can affect assembly and disassembly spelling. The FIXME about table placement indicates maintainability debt.

## Test/Build Signals

Build signals include successful compilation of consumers that include `_TMS320_H_` once and reference the static table/end-pointer symbols. Functional tests should cover lowercase and uppercase register spellings, every indirect-addressing displacement mode, signed/unsigned/float immediates, PC-relative branches, stack/rotate modifiers, and representative parallel `q_*` templates. Round-trip assembly/disassembly tests are especially useful for alias and conditional branch entries.
