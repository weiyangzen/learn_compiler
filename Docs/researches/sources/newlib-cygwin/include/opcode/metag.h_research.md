# Research: sources/newlib-cygwin/include/opcode/metag.h

## Purpose

`metag.h` defines Imagination Technologies Meta register tables, condition tables, opcode templates, encoding categories, architecture feature flags, operand masks, and helper declarations for GAS and GDB Meta support. It is the central static metadata source for general-purpose, FPU, DSP, and DSP-template instruction parsing and disassembly.

## Important APIs and Data Structures

- `enum metag_unit` names register units such as control, data, address, PC, RD, trigger, template, FPU, DSP template table, accumulators, and DSP RAM banks.
- `metag_reg` rows populate `metag_regtab`, `metag_dsp_regtab`, and `metag_dsp_tmpl_regtab`. These tables map textual register names to units and register numbers, including aliases and DSP load/store template forms.
- `metag_acf` and `metag_acftab` map ACF register parts.
- `enum insn_encoding` classifies decode/encode handlers such as MOV, GET/SET, branch, ALU, shift, cache, FPU, DSP, and DSP template encodings.
- `enum insn_type` separates GP, FPU, DSP, and DSP-FPU instructions.
- `insn_template` records mnemonic, core flags, opcode, mask, instruction type, encoding category, and argument-type flags.
- Core feature flags include `CoreMeta11`, `CoreMeta12`, `CoreMeta21`, `FpuMeta21`, and `DspMeta21`.
- DSP and GP argument flags such as `DSP_ARGS_1`, `DSP_ARGS_IMM`, `DSP_ARGS_DSP_SRC1`, and `GP_ARGS_QR` refine parser expectations.
- Condition enums/tables (`cond_code`, `scond_code`, `split_condition`, `fcond_code`) map suffixes for integer, split, DSP, and FPU conditions.
- Macros `COND_INSN`, `FCOND_INSN`, and `TEMPLATE_INSN` expand a single logical opcode pattern into many suffix-specific table entries.
- `metag_optab[]` is the large static instruction-template table. Tail masks such as `UNIT_MASK`, `REG_MASK`, `IMM16_MASK`, `IMM24_MASK`, and `TEMPLATE_REGS_MASK` define field sizes.
- Helper declarations include `metag_get_set_size_bytes`, `metag_get_set_ext_size_bytes`, and `metag_cond_set_size_bytes`.

## Control Flow

Assembler and disassembler code scan register and condition tables to turn text into unit/register numbers and condition codes. Instruction lookup scans `metag_optab[]` in order, matching mnemonic, feature flags, opcode, mask, instruction type, and encoding category. The `encoding` field chooses the specialized parser or printer for the instruction family, while `arg_type` flags refine DSP and quick-rotate operand handling.

Table generation is macro-heavy. `COND_INSN` and `FCOND_INSN` generate standard, integer-condition, alias, and FPU-condition suffix variants by OR-ing condition codes into the opcode at a specified field shift. `TEMPLATE_INSN` generates DSP template mnemonics `T0` through `TF`. The file explicitly warns that `metag_optab[]` ordering is extremely important, so first-match behavior is part of the control flow.

## Dependencies

The header has no include guard and no external includes in the visible content. It depends on consumers sharing the static table definitions by inclusion, because many tables are `static const` in the header. External implementations must provide the declared size helper functions. Parser/disassembler code must understand every `ENC_*` category and the operand masks defined at the tail.

## Integration Points

This file integrates Meta register-name parsing, condition suffix parsing, instruction feature gating, opcode/mask matching, and encoding-family dispatch. It supports GP, FPU, DSP, and DSP-template instructions in one table. Register aliases such as `TXSTATUS`/`CT.2` and DSP template load/store variants are resolved here before encoding. Size helper functions connect opcode bits to byte sizes for GET/SET-style instructions.

## Risks

The largest risk is table order: a broader mask placed before a narrower one can change accepted syntax or disassembly. Conditional macros generate many entries, so a wrong field shift or base opcode multiplies into many bad mnemonics. Since static tables live in the header, including it in multiple translation units duplicates data and makes compile-time type consistency important. DSP template register tables are ordered for longest-string matching; reordering can make the parser consume a shorter alias first.

## Test and Build Signals

Build signals include successful compilation of Meta assembler/disassembler users and definitions for the three declared helper functions. Test signals include register parsing for aliases and DSP template forms, condition suffix parsing for integer/FPU/DSP variants, GP/FPU/DSP instruction assembly/disassembly, feature gating for Meta11/12/21/FPU/DSP, GET/SET size helper coverage, and regression tests that exercise first-match ordering in `metag_optab[]`.
