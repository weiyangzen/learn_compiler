# Research: sources/yasm/modules/arch/x86/x86arch.h

## Purpose
`x86arch.h` is the shared private contract for Yasm's x86 architecture module. It defines CPU feature bit numbers, parser-mode state, register and prefix encodings, effective-address storage, and bytecode payload structures used by the x86 parser/finalizer/emitter pipeline.

## Important APIs/Data Structures
- `CPU_*` constants define the bit positions used in `wordptr` CPU capability vectors. Instruction tables and `.cpu` parsing compare against these bits.
- `enum x86_parser_type` distinguishes NASM, TASM, and GAS parsing; `PARSER(arch)` maps GAS Intel syntax back onto NASM-style parsing for some checks.
- `yasm_arch_x86` extends `yasm_arch_base` with CPU enable vectors, parser/mode/address-size flags, strict/default-rel behavior, and NOP style.
- `x86_expritem_reg_size`, `x86_parse_insn_prefix`, `x86_parse_targetmod`, `x86_jmp_opcode_sel`, and `x86_rex_bit_pos` encode register classes, parsed prefixes, target modifiers, relative jump selection, and REX bit positions.
- `x86_effaddr` extends `yasm_effaddr` with x86-specific ModR/M, SIB, and VSIB state.
- `x86_common`, `x86_opcode`, `x86_insn`, `x86_jmp`, and `x86_jmpfar` are the bytecode contents emitted after instruction finalization.
- Declared APIs include REX calculation, effective-address creation/destruction/printing, bytecode transforms, prefix application, effective-address validation, CPU/register/prefix lookup, numeric conversion, and empty-instruction creation.

## Control Flow
The header is not executable by itself, but it shapes the pipeline: identifier recognition creates `x86_id_insn` bytecodes, finalization converts them to `x86_insn`, `x86_jmp`, or `x86_jmpfar`, expression checking fills `x86_effaddr`, and bytecode callbacks consume these structures to calculate lengths and emit bytes.

## Dependencies
It includes `libyasm/bitvect.h` and assumes libyasm core types such as `yasm_arch_base`, `yasm_effaddr`, `yasm_expr`, `yasm_bytecode`, `yasm_value`, `yasm_floatnum`, and `yasm_intnum` are already available through surrounding includes.

## Integration Points
`x86bc.c`, `x86expr.c`, `x86id.c`, `x86cpu.gperf`, and `x86regtmod.gperf` all rely on these constants and structures. Generated instruction tables must use the same CPU bit numbers, operand sizes, prefixes, and register encodings declared here.

## Risks
- CPU bit positions are ABI-like within the module; changing them without regenerating or auditing tables can enable or reject the wrong instructions.
- Register encoding packs class and number into one integer, so consumers must mask with `~0xFUL` and `0xF` consistently.
- `x86_effaddr.need_sib` uses `0xff` as an unknown sentinel, which can be misread as true if code does not distinguish unknown from required.
- `rex == 0xff` means "REX forbidden", not an emitted prefix.

## Test/Build Signals
Successful builds require every C file and generated gperf output to agree with this header. Strong test signals include x86 assembly cases covering CPU-gated instructions, 16/32/64-bit addressing, REX/high-byte register conflicts, GAS vs NASM parsing, far/near/short jumps, and VSIB memory operands.
