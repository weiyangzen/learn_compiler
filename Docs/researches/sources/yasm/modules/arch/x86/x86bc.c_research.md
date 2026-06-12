# Research: sources/yasm/modules/arch/x86/x86bc.c

## Purpose
`x86bc.c` implements x86 bytecode callbacks and utility functions. It owns conversion from finalized x86 instruction/jump payloads into sized bytecode, including REX handling, prefix ordering, ModR/M and SIB emission, displacement/immediate output, relative jump relaxation, and integer byte serialization.

## Important APIs/Data Structures
- `x86_bc_callback_insn`, `x86_bc_callback_jmp`, and `x86_bc_callback_jmpfar` bind destroy/print/finalize/calc_len/expand/tobytes hooks for normal instructions, relative jumps, and direct far jumps.
- `yasm_x86__set_rex_from_reg()` extracts the low three register bits and mutates the REX byte or forbids REX for AH/BH/CH/DH style registers.
- `yasm_x86__bc_transform_insn()`, `yasm_x86__bc_transform_jmp()`, and `yasm_x86__bc_transform_jmpfar()` replace an identifier bytecode with an emission bytecode.
- `yasm_x86__ea_init()`, `yasm_x86__ea_set_disponly()`, `yasm_x86__ea_create_reg()`, `yasm_x86__ea_create_expr()`, and `yasm_x86__ea_create_imm()` allocate or initialize effective-address payloads.
- `yasm_x86__bc_apply_prefixes()` merges parsed prefixes into `x86_common` and optional REX state.
- Static `*_calc_len`, `*_expand`, and `*_tobytes` functions implement size computation, span expansion, and final byte output.

## Control Flow
Identifier finalization in `x86id.c` creates `x86_insn`, `x86_jmp`, or `x86_jmpfar` and calls the transform helpers. During length calculation, normal instructions validate effective addresses through `yasm_x86__expr_checkea()`, choose displacement and immediate lengths, optionally shorten VEX prefixes, and add prefix/opcode/REX lengths. Relative jumps initially choose short form when possible, register a span, and expand to near form if the span resolver finds the target out of range. During `tobytes`, the file emits common prefixes, special prefixes, REX or VEX/XOP prefix bytes, opcode bytes, ModR/M/SIB, displacements adjusted for IP-relative addressing, and immediates.

## Dependencies
This file depends on libyasm bytecode, value, expression, section, and diagnostic APIs from `<libyasm.h>`, plus shared x86 declarations in `x86arch.h`. It calls `yasm_x86__expr_checkea()` from `x86expr.c` and expects object format output callbacks to handle values and relocations.

## Integration Points
The instruction finalizer relies on this file to own bytecode lifetime and output. The span resolver depends on `add_span` calls for short displacements and sign-extended immediates. Object formats see the results through `output_value()` calls for immediate, displacement, segment, and offset fields. GAS parsing integration appears in `yasm_x86__ea_create_expr()`, which rewrites `foo+rip` into a WRT-RIP expression.

## Risks
- REX state is overloaded: `0` is absent, real values emit, and `0xff` forbids REX. Incorrect handling can allow illegal high-byte register encodings.
- `x86_bc_insn_expand()` has delicate length adjustments for span-driven displacement and sign-extended immediate expansion.
- VEX prefix shortening is delayed until enough REX information is known; changing operand processing can break the two-byte VEX optimization.
- IP-relative output mutates the displacement expression by adding `-bc->len`; repeated output or unexpected reuse would be risky.
- Prefix ordering is architecturally significant, especially TSX hints, LOCK/REP, operand/address overrides, segment override, and REX.

## Test/Build Signals
Build success depends on bytecode callback signatures matching libyasm. Behavioral tests should cover REX conflicts, high 8-bit registers, VEX/XOP encodings, short-to-near jump relaxation, sign-extended immediate shrinking/expansion, 16-bit forced address forms, RIP-relative displacement adjustment, MemOffs/displacement-only output, and far jump segment:offset emission.
