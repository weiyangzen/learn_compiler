# Research: sources/nasm/travis/test/vex.asm

## Purpose
This fixture validates explicit prefix decorators for REX, VEX2, VEX3, and EVEX, including expected error handling.

## Important APIs/Data Structures
It uses `bits 64`, scalar integer and SIMD instructions, and NASM prefix decorators such as `{rex}`, `{vex}`, `{vex2}`, `{vex3}`, and `{evex}`. It also uses high-byte registers, extended XMM registers, and addressing forms involving `r8`.

## Control Flow
The normal path assembles valid decorated and undecorated instructions, including register and memory VCOMISD forms. Under `%ifdef ERROR`, two pass-sensitive groups exercise invalid prefix/register/address combinations depending on `ERROR` value.

## Dependencies
It depends on decorator parsing, prefix selection constraints, high-byte register restrictions with REX, VEX addressability rules, EVEX support, and 32-bit/64-bit mode switching in the error branch.

## Integration Points
The paired JSON defines one optimized binary test and two expected-error tests for early and late prefix failures.

## Risks
The comments note that errors can be caught in different passes, so diagnostic stability is fragile. A prefix-selection change could silently choose a legal alternate encoding unless explicit decorators are honored strictly.

## Test/Build Signals
The normal run must match `vex.bin`; `-DERROR=1` and `-DERROR=2` must match `vex1.stderr` and `vex2.stderr`.
