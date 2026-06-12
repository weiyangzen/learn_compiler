# Research: sources/nasm/disasm/disasm.c

## Purpose
`disasm.c` is the main Netwide Disassembler decoder and formatter. It consumes x86 instruction bytes, applies prefix state, searches NASM's generated disassembler instruction templates, decodes operands into an `insn`, and prints NASM-syntax assembly text. It also supplies `eatbyte()` for fallback single-byte output when a complete instruction cannot be decoded.

## Important APIs/Data Structures
- Public entry points: `disasm(...)` returns decoded instruction length and writes formatted assembly; `eatbyte(...)` emits a standalone prefix mnemonic or `db 0xNN`.
- Internal segment operand flags (`SEG_RELATIVE`, `SEG_RMREG`, `SEG_RMMEM`, displacement-size flags, `SEG_DFV`) are stored in `operand.segment` to distinguish decoded registers, memory, relative targets, and display hints.
- Register helpers (`whichreg`, `whichbreg`, `whichrreg`, `implicit_reg`) map opflags and REX/VEX/EVEX extension bits to generated register enums and names.
- `do_ea()` decodes ModRM/SIB addressing for 16/32/64-bit modes, including RIP-relative addressing and VSIB vector indexes.
- `matches()` is the template interpreter for `itemplate.code` bytecodes.

## Control Flow
`disasm()` first calls `parse_prefixes()` to obtain legacy and REX/VEX/EVEX prefix state, adjusts the maximum legal instruction length, selects an opcode table from `ndisasm_itable[prefix.rex.xmap]`, and iterates candidate templates for the opcode byte. Each candidate is passed to `matches()`, which interprets bytecode operations, validates mode/prefix requirements, decodes immediates and ModRM operands, and performs final operand fixups. `disasm()` then chooses the best candidate by explicit prefix count and preferred CPU/vendor flags, formats prefixes, mnemonic, and operands, adds autosync points for relative targets, and returns the total length.

## Dependencies
The file includes `disasm.h`, `sync.h`, `insns.h`, `tables.h`, `regdis.h`, `bytesex.h`, and `disp8.h`. It relies on generated instruction/register tables (`ndisasm_itable`, `nasm_insn_names`, `nasm_reg_names`, register decode arrays) and common NASM bitfield helpers, endian readers, operand flags, prefix names, and instruction flags.

## Integration Points
`ndisasm.c` calls `disasm()` in its input loop and falls back to `eatbyte()` if decoding fails or would cross a sync point. `prefix.c` supplies `parse_prefixes()`. `sync.c` receives autosync markers for relative branch targets. Shared structures from `nasm.h` make this decoder use the same `insn` and `operand` model as the assembler.

## Risks
The template bytecode interpreter is dense and tightly coupled to generated table encodings, so changes in `insns.pl`/generated tables can silently break decoding if bytecode meanings drift. EVEX/VEX matching has many masked exception bits and must distinguish memory versus register operands correctly. Formatting uses repeated `snprintf()` into caller-provided buffers but tracks `slen` manually, so truncation behavior and negative remaining sizes deserve care.

## Test/Build Signals
Build signals include successful compilation of ndisasm with generated tables and no unknown bytecode diagnostics. Behavioral tests should disassemble representative 16/32/64-bit encodings, REX/REX2, VEX/XOP/EVEX instructions, compressed disp8 operands, relative branches with autosync, and malformed/truncated input that should fall back to `eatbyte()`.
