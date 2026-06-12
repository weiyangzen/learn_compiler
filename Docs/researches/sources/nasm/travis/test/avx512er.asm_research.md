# Research: sources/nasm/travis/test/avx512er.asm

## Purpose

This file tests AVX-512ER instruction encodings in NASM. It is converted from a gas x86-64 AVX512ER Intel-syntax test and contains 122 `testcase` rows.

Coverage includes `vexp2ps`, `vexp2pd`, `vrcp28ps`, `vrcp28pd`, `vrcp28ss`, `vrcp28sd`, `vrsqrt28ps`, `vrsqrt28pd`, `vrsqrt28ss`, and `vrsqrt28sd`.

## Important APIs/Data Structures

The file uses the common `testcase expected_bytes, source_instruction` macro. The important encoded data includes EVEX byte streams, ZMM and XMM operands, opmask forms, zeroing forms, SAE decorators, scalar and packed floating-point instruction variants, memory operands, broadcast forms, and displacement boundary cases.

Notable operand features include `{sae}`, `{k7}`, `{k7}{z}`, `DWORD [mem]{1to16}`, `QWORD [mem]{1to8}`, scalar memory forms, and high registers such as `zmm30`, `xmm30`, `zmm29`, and `xmm29`.

## Control Flow

After declaring the macro and `bits 64`, the file lists packed exponent, packed reciprocal, scalar reciprocal, packed reciprocal-square-root, and scalar reciprocal-square-root cases. NASM processes each testcase linearly. The macro's branch is selected by the runner options, with `SRC` assembling the instruction and `BIN` available to emit byte arrays.

## Dependencies

The test depends on NASM's EVEX encoder, AVX512ER instruction-table entries, high-register encoding, opmask parsing, SAE decorator handling, scalar versus packed operand validation, memory broadcast validation, and x86-64 addressing with compressed displacement handling.

## Integration Points

`sources/nasm/travis/test/avx512er.json` registers this source as the `avx512er` binary-format test and names `avx512er.bin` as the output. The assembly file is an integration point for any parser or encoder code that handles AVX512ER-specific approximate math instructions.

## Risks

Packed and scalar variants have similar mnemonics and operands but different encoding details. SAE and masking are also sensitive because they occupy EVEX fields and are only valid for specific forms. The displacement boundary cases stress compressed displacement scaling for full-vector memory and broadcast memory operands.

The test does not execute the approximate math operations, so it cannot validate numeric behavior.

## Test/Build Signals

The expected signal is successful assembly of the `avx512er` test and stable generation of `avx512er.bin`. Failures point to AVX512ER mnemonic registration, EVEX field selection, SAE handling, mask handling, memory broadcast, or compressed displacement regressions.
