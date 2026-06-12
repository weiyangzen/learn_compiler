# Research: sources/valgrind/VEX/priv/objdump/s390-dis.c

## Purpose
`objdump/s390-dis.c` embeds a trimmed GNU S390 disassembler for VEX. It decodes up to six S390 instruction bytes using the opcode/operand tables, formats mnemonic and operands into a static string buffer, and exposes `s390_disasm` for VEX diagnostics.

## Important APIs/Data Structures
- Global decoder state includes `opc_index[256]`, `current_arch_mask`, option flags, and `pad_mnemonic`.
- `disassemble_init_s390` builds the first-byte opcode index and selects z/Architecture mode.
- Helpers include `s390_insn_length`, `s390_insn_matches_opcode`, `s390_extract_operand`, `operand_count`, `skip_optargs_p`, `skip_optargs_zero_p`, and `opcode_mask_more_specific`.
- `s390_print_insn_with_opcode` formats mnemonic and operands according to `s390_operand` flags.
- `print_insn_s390` finds the best opcode match, sets branch metadata, and prints one instruction.
- `SFILE`, `sprintf_cb`, `objdump_print_pcrel`, `s390_disasm_init`, and `s390_disasm` adapt objdump callbacks to a VEX string-returning API.

## Control Flow
On first `s390_disasm` call, `s390_disasm_init` initializes a static `disassemble_info`, builds the opcode index, installs the PC-relative printer, and configures a static `SFILE`. Each decode resets the buffer, sets mnemonic padding, computes instruction length from the first byte, scans all opcodes with the same first byte, picks the most specific mask match available in z/Architecture mode, prints operands, and returns the buffer or `NULL` on failure.

## Dependencies
The file includes `s390.h` and `s390-opc.c` data through external tables, `dis-asm.h`/`dis-init.c` interfaces, `main_util.h` for `vex_strlen`, `vex_sprintf`, `vex_vsprintf`, and `vassert`, plus `s390_defs.h` for `S390_MAX_MNEMONIC_LEN` and `s390_disasm.h` for the exported prototype.

## Integration Points
VEX S390 code can call `s390_disasm` to produce human-readable instruction text for diagnostics or tracing. The decoder relies on `s390_opcodes`, `s390_num_opcodes`, and `s390_operands` from `s390-opc.c`/`s390-opc.tab`. It uses the reduced objdump callback interface to keep formatting logic close to upstream while avoiding full BFD integration.

## Risks
The returned string is held in a static buffer and is overwritten on the next call, so it is not reentrant or thread-safe. `SFILE.buf` is fixed at 128 bytes and `sprintf_cb` asserts on overflow. The upstream fallback printing for unknown bytes is disabled; failed matches return `NULL`. There is a suspicious duplicated `return false;` in `skip_optargs_zero_p`, unreachable in effect but worth noting during upstream syncs. Only z/Architecture mode is active in the enabled code.

## Test/Build Signals
Build signals include successful compilation with the reduced objdump headers and opcode tables. Runtime signals include correct disassembly for representative 2, 4, and 6-byte S390 instructions, correct optional-operand suppression, correct PC-relative formatting as `.+offset`/`.-offset`, branch classification metadata, and `NULL` for unknown instructions.
