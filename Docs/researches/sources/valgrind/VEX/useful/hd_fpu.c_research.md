# Research: sources/valgrind/VEX/useful/hd_fpu.c

## Purpose

`hd_fpu.c` is a historical Heimdall implementation of much of the x86 floating-point instruction set. It models x87 stack state, converts between 80-bit saved images and internal `double` registers, decodes ESC opcodes `0xD8` through `0xDF`, and executes supported FP instructions against emulator memory/register helpers.

## Important APIs and Data Structures

- Global state is external: `m_fpu_state`, `m_fpu_data_regs`, x87 environment offsets, tag constants, memory helpers, decoder helpers, and debug macros come from `hd_include.h`.
- `fp_unpack_data_regs()` and `fp_repack_data_regs()` bridge saved x87 stack-order register images and internal register-order `double` storage.
- `fp_double_from_extended()` and `fp_extended_from_double()` convert simplified 80-bit extended images to/from host `double`.
- Stack helpers include `fp_get_tos()`, `fp_set_tos()`, `fp_STno_to_regno()`, `fp_push()`, `fp_pop()`, tag getters/setters, and register getters/setters.
- Arithmetic/comparison helpers include `fp_do_op_ST_ST()`, `fp_do_op_mem_ST_0()`, `fp_do_COM_ST_ST()`, `fp_do_COM_mem_ST_0()`, and special calculations for `FYL2X`, `FYL2XP1`, `F2XM1`, `FSCALE`, and `FPREM`.
- `do_one_insn_fp(Addr r_eip, UChar first_opcode)` is the main decoder/executor entry point.

## Control Flow

Before executing an instruction, `do_one_insn_fp()` asserts that all FP exceptions are masked and no unmasked exception summary is pending. It reads the ModRM byte and branches by the first x87 opcode byte. For memory forms, it decodes opcode extension and addressing with `regno_from_modRM()` and `amode_from_modRM()`. For register forms, the full ModRM byte selects the operation.

Instruction execution generally checks stack tags, reads source values from memory or `ST(i)`, computes with host `double`/libm, writes the destination, updates condition/status bits, and optionally pops the stack. Unsupported opcode combinations reach `unhandled`, emit a debug message, and panic.

## Dependencies

The file depends on `hd_include.h`, libm functions (`log`, `exp`, `floor`, `atan2`, `sqrt`, `rint`, `sin`, `cos`, `fabs`, `isnan`, `isinf`, `finite`), emulator memory accessors (`getIMem*`, `setIMem*`, float/double stores), register setters, ModRM decoding helpers, and Heimdall debugging/panic infrastructure.

## Integration Points

This code integrates with an x86 emulator dispatch path that routes ESC FP opcodes into `do_one_insn_fp()`. It also connects real CPU save/restore images to simulated state via unpack/repack functions. Its instruction coverage and limitations are relevant historical context for VEX's later x87 modeling.

## Risks

The file warns that arithmetic uses host IEEE doubles, not true x87 80-bit internal precision, so precision-sensitive programs can differ. Exception handling assumes all exceptions are masked and uses default fixups. Non-normal values are described as minimally supported. Several instructions are incomplete or approximate, unsupported opcodes panic, and there appear to be duplicated/comment-glitched lines in the source around `FPREM` and `0xDD` comments.

## Test and Build Signals

Signals include successful Heimdall build with compatible `hd_include.h`, correct execution of supported x87 arithmetic/load/store/compare instructions, matching stack tag/top behavior across pushes and pops, and regression coverage for unhandled opcode panics, masked-exception assumptions, integer conversions, and memory-form decoding.
