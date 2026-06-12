# Research: sources/yasm/modules/arch/x86/x86id.c

## Purpose
`x86id.c` performs x86 identifier recognition and instruction finalization. It matches parsed instruction operands against generated instruction tables, reports operand/CPU errors, converts operands into `x86_insn`, `x86_jmp`, or `x86_jmpfar` bytecode payloads, applies modifiers, and parses instruction prefixes.

## Important APIs/Data Structures
- Opcode modifier constants `MOD_*` describe table-driven edits to prefixes, opcode bytes, spare fields, immediate bytes, operand/address size, default 64-bit size, and VEX data.
- `enum x86_gas_suffix_flags`, `enum x86_misc_flags`, `enum x86_operand_type`, `enum x86_operand_size`, `enum x86_operand_targetmod`, `enum x86_operand_action`, and `enum x86_operand_post_action` define the instruction-table matching language.
- `x86_info_operand` describes expected operand kind, size strictness, address-size constraints, target modifier, action, and post-action.
- `x86_insn_info` describes one encodable instruction form.
- `x86_id_insn` stores parsed instruction state until finalization.
- `x86_find_match()` performs the core table scan, including CPU, mode, AVX, parser, suffix, operand type, size, and target-modifier checks.
- `x86_id_insn_finalize()` converts a matched form into final bytecode contents.
- `yasm_x86__parse_check_insnprefix()` recognizes instruction mnemonics and prefixes.
- `yasm_x86__create_empty_insn()` creates an empty instruction bytecode that can carry prefixes.

## Control Flow
The parser calls `yasm_x86__parse_check_insnprefix()` with an identifier. This function lowercases it, looks in generated NASM/TASM or GAS tables, returns a prefix value for prefix records, or creates an `x86_id_insn` bytecode for instruction records. At finalize time, operands are normalized, GAS operands may be reversed, GAS relative jumps may convert non-dereferenced memory to immediates, and `x86_find_match()` chooses the first valid instruction form. Relative and far jumps branch to specialized finalizers; other instructions allocate `x86_insn`, apply table modifiers, assign operands to EA/immediate/spare/opcode/VEX fields, process postponed actions, apply user prefixes, convert VEX/XOP metadata, clear transferred operands, and transform the bytecode through `x86bc.c`.

## Dependencies
This file includes generated instruction data from `x86insns.c`, `x86insn_nasm.c`, and `x86insn_gas.c`, but those generated files are outside this work item. It depends on libyasm instruction, operand, symbol, expression, bytecode, bitvector, and diagnostic APIs and on shared x86 contracts in `x86arch.h`.

## Integration Points
It sits between the parser and byte emitter. Parser code uses its prefix/instruction lookup and later attaches operands to the `yasm_insn` inside `x86_id_insn`. `x86bc.c` receives the final bytecode payloads. `x86expr.c` receives memory expressions and VSIB/default-rel hints through `x86_effaddr`. CPU feature data from `x86cpu.gperf` controls availability warnings/errors.

## Risks
- First-match-wins table scanning means instruction table order is semantically important.
- GAS operand reversal and jump dereference conversion are mode-sensitive and easy to regress.
- Several operand actions transfer ownership of expressions or EAs and then clear operand types to prevent double-free.
- VEX/XOP conversion packs prefix bytes into `special_prefix` and opcode fields, with assumptions about opcode leading bytes.
- Error diagnosis uses bypass matching heuristics; changes can make diagnostics misleading even if encoding still works.

## Test/Build Signals
Build signals include successful generation/inclusion of x86 instruction tables and no callback signature mismatches. Behavioral tests should cover NASM/TASM/GAS mnemonic lookup, GAS suffixes and operand order, CPU-gated instructions, invalid 64-bit-only/not-64 forms, segment overrides, default-rel memory, VEX/XOP encodings, relative/far jumps, immediate post-actions, short MOV optimization, and detailed operand-size mismatch errors.
