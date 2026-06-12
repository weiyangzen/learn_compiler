# Research: sources/nasm/travis/test/avx512-vp2intersect.asm

## Purpose

This file tests NASM encoding for AVX512-VP2INTERSECT instructions. It contains 16 `testcase` rows covering `VP2INTERSECTD` and `VP2INTERSECTQ` forms with explicit EVEX encoding.

The cases exercise XMM, YMM, and ZMM register widths, mask-register destinations, register and memory operands, and broadcast memory forms.

## Important APIs/Data Structures

The local `testcase` macro has the same two-path contract as the other NASM encoding tests:

- `BIN` emits the expected bytes through `db`.
- `SRC` assembles the instruction operand form.

The important instruction data includes EVEX byte sequences beginning with `0x62`, explicit `{evex}` decorators, `k2` mask destinations, vector operands such as `xmm1`, `ymm1`, `zmm3`, and memory sizes `oword`, `yword`, `zword`, `dword`, and `qword`.

## Control Flow

The file declares the macro, sets `bits 64`, then processes each testcase linearly. Under `-DSRC`, NASM encodes each `VP2INTERSECT*` instruction. Under `-DBIN`, it emits the expected byte arrays directly. The matching JSON defines both paths: an update-capable `-Ox -DSRC` test and a non-updating `-O0 -DBIN` reference path.

## Dependencies

The file depends on 64-bit NASM parsing, EVEX prefix support, AVX512-VP2INTERSECT opcode definitions, mask register handling, and memory broadcast syntax such as `{1to4}`, `{1to8}`, and `{1to2}`.

## Integration Points

`sources/nasm/travis/test/avx512-vp2intersect.json` binds this assembly file to the `avx512-vp2intersect` test id and the `avx512-vp2intersect.bin` output. The test is an integration point for any NASM code that handles EVEX map/opcode selection, W-bit selection for D versus Q element width, vector-length bits, and broadcast validation.

## Risks

The main risk is silently accepting or rejecting the wrong operand-size combination. `VP2INTERSECTD` and `VP2INTERSECTQ` differ primarily by element width and EVEX fields, so table mistakes can produce plausible but wrong byte streams. Broadcast forms are also sensitive because the memory element size differs from the full vector memory size.

## Test/Build Signals

Success means the source path assembles to `avx512-vp2intersect.bin` and the raw byte path remains stable. A failure in this file is a targeted signal for VP2INTERSECT EVEX encoding, mask destination parsing, vector-length selection, or broadcast-form validation.
