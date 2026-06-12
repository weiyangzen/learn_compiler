# Research: sources/nasm/travis/test/avx512bmm.asm

## Purpose

This file tests NASM encoding for AVX512BMM instructions. It contains 20 `testcase` rows covering `VBMACOR16X16X16`, `VBMACXOR16X16X16`, and `VBITREV`.

The cases focus on EVEX encodings for YMM and ZMM binary matrix multiply/accumulate forms and XMM/YMM/ZMM bit-reversal forms, including masked zeroing and memory operands.

## Important APIs/Data Structures

The `testcase` macro is the file's local testing API. It either emits the expected byte list under `BIN` or assembles the instruction under `SRC`.

Important operand data includes:

- EVEX-prefixed byte arrays starting with `0x62`.
- Vector registers `xmm`, `ymm`, and `zmm`.
- Masked zeroing forms such as `xmm2{k1}{z}`.
- Memory operands with explicit sizes `oword`, `yword`, and `zword`.
- A complex addressing form, `[rsp+rsi*8-0x1e240]`, used to exercise SIB and signed displacement encoding.

## Control Flow

After macro definition and `bits 64`, the file lists four OR-accumulate BMM cases, four XOR-accumulate BMM cases, and twelve `VBITREV` cases. The assembler processes them in order. The selected `SRC` or `BIN` branch is controlled by the JSON options.

## Dependencies

The test depends on NASM's 64-bit addressing parser, EVEX encoder, AVX512BMM instruction-table entries, register class validation, opmask and zeroing syntax, and memory-size validation.

## Integration Points

`sources/nasm/travis/test/avx512bmm.json` registers this file as the `avx512bmm` test and targets `avx512bmm.bin`. The file is a narrow integration point for instruction-table rows that are less common than mainstream AVX-512 instructions, especially the BMM-specific opcodes and `VBITREV`.

## Risks

The BMM instruction names and operand forms are specialized, so regressions can hide if only common AVX-512 tests are run. The `[rsp+rsi*8-0x1e240]` operand stresses base/index encoding and negative displacement handling. Masked zeroing on `VBITREV` must be accepted only where the instruction form permits it.

## Test/Build Signals

The expected signal is successful generation of `avx512bmm.bin` from the source path and stable byte output from the reference path. Failures usually indicate EVEX field selection problems, unsupported mnemonic registration, incorrect memory operand size handling, or addressing encoding regressions.
