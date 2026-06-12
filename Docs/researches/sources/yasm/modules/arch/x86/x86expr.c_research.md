# Research: sources/yasm/modules/arch/x86/x86expr.c

## Purpose
`x86expr.c` validates and lowers x86 memory expressions into concrete effective-address encoding state. It determines address size, extracts base/index/RIP/SIMD registers from expressions, computes ModR/M and SIB bytes, chooses displacement size, handles PC-relative addressing, and provides floating-point byte conversion.

## Important APIs/Data Structures
- `x86_checkea_reg3264_data` tracks register multipliers, VSIB mode, BITS, and effective address size for 32/64-bit addressing.
- `x86_checkea_reg16_data` tracks allowed 16-bit address registers: BX, SI, DI, and BP.
- `x86_expr_checkea_get_reg3264()` and `x86_expr_checkea_get_reg16()` identify legal address registers and replace register leaves with integer zero in the residual displacement expression.
- `x86_expr_checkea_distcheck_reg()` validates register expression algebra and distributes simple multiplication over register sums.
- `x86_expr_checkea_getregusage()` simplifies expressions, extracts WRT RIP, counts register multipliers, and leaves a pure displacement expression.
- `x86_checkea_calc_displen()` chooses no displacement, signed 8-bit displacement, or word-sized displacement.
- `yasm_x86__expr_checkea()` is the exported effective-address checker.
- `yasm_x86__floatnum_tobytes()` validates and writes floating-point constants.

## Control Flow
`yasm_x86__expr_checkea()` first infers address size from forced displacement size, register leaves, SIB needs, or current BITS. For 32/64-bit addresses it extracts register usage, validates VSIB constraints, selects base and index registers, handles special cases such as ESP/RSP as non-index, RIP-only addressing, default PC-relative addressing, and no-register disp32 in 64-bit mode. It then populates ModR/M and SIB state and delegates displacement-size selection. For 16-bit addresses it validates the limited BX/SI/DI/BP combinations through a lookup table and calculates displacement length. For MemOffs-style displacement-only operands it sets fixed displacement size without ModR/M/SIB.

## Dependencies
This file depends on libyasm expression, integer, value, bytecode, warning, and error APIs, plus x86 definitions from `x86arch.h`. It is called by `x86bc.c` during instruction length calculation and relies on effective-address objects produced by `x86bc.c`/`x86id.c`.

## Integration Points
Instruction matching in `x86id.c` marks memory operands as normal EA, MemOffs, MemrAX, VSIB XMM index, VSIB YMM index, PC-relative default, or no-split. Bytecode length and output in `x86bc.c` depend on this file setting `need_modrm`, `valid_modrm`, `need_sib`, `valid_sib`, `disp.size`, and `disp.ip_rel` consistently.

## Risks
- The resolver mutates expression trees while scanning them; ownership and later simplification must stay correct.
- Algebra support is intentionally narrow. Complex but mathematically reducible register expressions may be rejected.
- Address-size inference from register use can silently select a non-default address size.
- Unknown displacement values default to byte displacement plus a critical span in some cases, so span handling must remain synchronized with `x86bc.c`.
- VSIB logic depends on SIMD registers occupying synthetic register slots after GPR/RIP entries.

## Test/Build Signals
Good tests include 16-bit address forms, invalid 16-bit combinations, 32/64-bit SIB forms, ESP/RSP and R12 base handling, EBP/R13 displacement-required forms, RIP-relative and default-rel addressing, forced displacement sizes, unknown displacement relaxation, VSIB XMM/YMM indexes, illegal register multipliers, and MemOffs operands in 16/32/64-bit modes.
