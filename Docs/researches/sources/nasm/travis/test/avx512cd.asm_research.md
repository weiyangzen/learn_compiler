# Research: sources/nasm/travis/test/avx512cd.asm

## Purpose

This file tests AVX-512CD instruction encodings in NASM. It is converted from a gas x86-64 AVX512CD Intel-syntax test and contains 84 `testcase` rows.

The covered instruction families are `vpconflictd`, `vpconflictq`, `vplzcntd`, `vplzcntq`, `vptestnmd`, `vptestnmq`, `vpbroadcastmw2d`, and `vpbroadcastmb2q`.

## Important APIs/Data Structures

The local `testcase` macro stores the expected byte stream and the source instruction together. In `BIN` mode it emits bytes directly; in `SRC` mode it assembles the instruction.

Important encoded data includes EVEX prefixes, high-numbered ZMM registers such as `zmm30` and `zmm29`, opmask registers such as `k5`, `k6`, and `k7`, masked and zero-masked forms, broadcast memory forms, compressed displacement boundary cases, and complex x86-64 addressing such as `[rax+r14*8+0x123]`.

## Control Flow

The file defines the macro, sets `bits 64`, and then lists the AVX512CD cases in grouped order. The first groups validate conflict detection and leading-zero count instructions. Later groups validate mask-producing test instructions and mask-to-vector broadcasts.

There is no runtime branching beyond the preprocessor-controlled `SRC` and `BIN` macro branches.

## Dependencies

The file depends on NASM's AVX-512 EVEX encoder, 64-bit effective-address encoding, compressed displacement handling, opmask syntax, zeroing-mask syntax, memory broadcast syntax, and AVX512CD instruction definitions.

## Integration Points

`sources/nasm/travis/test/avx512cd.json` registers this file as the `avx512cd` binary-format test with output `avx512cd.bin`. This test is directly sensitive to instruction table changes for conflict detection, leading-zero count, mask test, and mask broadcast instructions.

## Risks

Compressed displacement forms are a key risk: the test includes positive and negative displacements near compact-encoding boundaries, including full-vector memory forms and scalar broadcast forms. Another risk is confusing D and Q variants, since both use similar syntax with different element width, broadcast count, and EVEX W-bit behavior.

The file validates encoding only. It does not execute instructions or check CPU feature detection.

## Test/Build Signals

The expected signal is a successful `avx512cd` assembly run under the JSON options, producing `avx512cd.bin`. Failures indicate parser or encoder regressions around AVX512CD mnemonics, opmask handling, compressed displacement, memory broadcast, or high-register EVEX fields.
