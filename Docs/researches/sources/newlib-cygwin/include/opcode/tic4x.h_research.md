# Research: sources/newlib-cygwin/include/opcode/tic4x.h

## Purpose

`tic4x.h` defines opcode metadata for the Texas Instruments TMS320C3x/C4x family. It provides CPU-family predicates, bitfield helpers, register and condition tables, indirect addressing modes, instruction-level feature flags, class macros for expanding families of instruction forms, and the final `tic4x_insts[]` opcode table.

## Important APIs/Data Structures

`IS_CPU_TIC3X` and `IS_CPU_TIC4X` classify processor version numbers. `EXTR`, `EXTRU`, `EXTRS`, `INSERTU`, and `INSERTS` are bitfield extraction/insertion helpers. `c4x_reg_t` enumerates base C3x registers and C4x expansion registers; aliases map `REG_IE`, `REG_IF`, and `REG_IOF` onto C3x meanings.

`tic4x_register_t` tables list C3x registers and C4x-only additions, with exported counts `tic3x_num_registers` and `tic4x_num_registers`. `tic4x_cond_t tic4x_conds[]` maps condition suffixes to condition codes and intentionally places preferred disassembly spellings later in alias groups. `tic4x_indirect_t tic4x_indirects[]` maps indirect-addressing syntaxes to modification numbers.

`tic4x_inst_t` describes an instruction row with `name`, `opcode`, `opmask`, compact argument string, and `oplevel`. Feature flags include `OP_C3X`, `OP_C4X`, `OP_ENH`, `OP_LPWR`, and `OP_IDLE2`. The many `*_CLASS_INSN` macros expand a small class definition into multiple concrete rows for register/direct/indirect/immediate/parallel variants. `tic4x_insts[]` is the generated instruction table and `tic4x_num_insts` is its count excluding the dummy sentinel.

## Control Flow

The header is data-driven. Compile-time macro expansion creates many `tic4x_inst_t` entries from class macros. Runtime consumers select registers, condition suffixes, indirect modes, and instruction rows by scanning tables and matching argument strings. The comments define how each argument character maps to bit ranges and operand classes, so the parser/encoder can dispatch from compact strings like `Q;R`, `@,R`, `A,P`, or parallel forms containing `|`.

## Dependencies

The file depends on external assembler/disassembler code that interprets the argument-string language, condition suffix placement, CPU-level flags, and bitfield helpers. It has no visible include guard in the inspected content, so repeated inclusion must be controlled by consumers. It also depends on C integer behavior for shift-based bit extraction and insertion.

## Integration Points

Integration points are the exported table symbols and counts: register tables, condition table, indirect table, and instruction table. The instruction table covers C3x baseline operations, C4x additions, conditional and delayed branches/calls, low-power instructions, parallel load/store and multiply/add forms, and aliases such as branch condition synonyms. The `oplevel` field lets consumers filter by target CPU variant or feature support.

## Risks

Large macro expansions make the final instruction table hard to audit manually; a class macro bug affects many mnemonics. Alias ordering is semantically important for disassembly output. `EXTR` and related macros assume suitable integer widths and signed-shift behavior. Static data in a header can duplicate storage across translation units. Because `tic4x_num_registers`, `tic4x_num_conds`, `tic4x_num_indirects`, and `tic4x_num_insts` are defined as `const` objects in the header, multiple external definitions can be a concern depending on C dialect and include pattern.

## Test/Build Signals

Build signals include successful compilation of the C3x/C4x opcode consumer and no duplicate-symbol errors from the header-defined `const` counts. Functional tests should cover CPU filtering, C3x versus C4x register names, condition-suffix aliases, direct and indirect addressing forms, compact argument string decoding, delayed branch/call variants, low-power feature instructions, and parallel instruction parsing. Disassembly tests should verify preferred condition spellings given the table ordering.
