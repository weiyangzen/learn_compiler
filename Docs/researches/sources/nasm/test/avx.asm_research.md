# Research: sources/nasm/test/avx.asm

## Purpose

`avx.asm` is a compact 64-bit AVX/SSE encoding regression test. It targets ambiguous operand forms around blend, scalar conversion, extraction, and packed floating-point conversion instructions.

## Important APIs/Data Structures

- `bits 64` enables long-mode register and memory syntax.
- Tested families include `blendvpd`, `vblendvpd`, `vcvtsi2sd`, `vpextr*`, `pextrw`, `vcvtpd2ps`, `vcvtpd2dq`, and `vcvttpd2dq`.
- Memory-size qualifiers include `dword`, `qword`, `oword`, and `yword`.

## Control Flow

The file is linear assembly. It first contrasts legacy `blendvpd` with AVX `vblendvpd` operand forms, then checks integer-to-scalar conversion from registers and memory, extraction to memory and integer registers, and conversion from packed double sources in `xmm`/`ymm` registers or sized memory.

## Dependencies

It depends on NASM's x86-64 AVX/SSE instruction matcher, register-size validation, explicit memory-size parsing, and handling of commented invalid/ambiguous forms.

## Integration Points

This fixture is useful for validating changes in operand matching where AVX instructions have two-operand aliases, three-operand canonical forms, or memory-size ambiguity.

## Risks

`vpextrq` and extraction to 32-bit versus 64-bit integer registers are easy to mishandle in long mode. The commented memory-unsized conversion cases show known ambiguity that should not be accidentally accepted without deliberate rule changes.

## Test/Build Signals

Success is clean 64-bit assembly for uncommented instructions and stable emitted bytes. A regression may show as an operand-size error, accidental acceptance of a commented ambiguous pattern if re-enabled, or byte changes in VEX/legacy opcode selection.
