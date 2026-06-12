# Research: sources/nasm/travis/test/avx-ne-convert.asm

## Purpose
This compact fixture validates VEX-form AVX-NE-CONVERT broadcast conversion syntax for `VBCSTNEBF162PS` in 64-bit binary output.

## Important APIs/Data Structures
The `%macro testcase 2` macro provides the same dual source/reference representation used by APX fixtures. The four testcase rows cover `{vex} VBCSTNEBF162PS` with `xmm1` and `ymm1` destinations and with simple `[rax]` or indexed `[rax+rcx*8]` word memory operands.

## Control Flow
The file starts with an inline `Testname` comment, defines the macro, enters `bits 64`, and emits four testcase rows. `SRC` mode assembles the VEX instructions; `BIN` mode emits their expected bytes.

## Dependencies
It depends on NASM support for the AVX-NE-CONVERT mnemonic, explicit `{vex}` decorator parsing, x86-64 addressing forms, and VEX prefix generation. There are no includes or labels.

## Integration Points
The paired JSON descriptor runs the fixture as `avx-ne-convert`. It is narrower than `avx.asm` and specifically exercises the new conversion/broadcast encoding surface with both XMM and YMM destinations.

## Risks
The primary risks are incorrect VEX prefix bits for destination vector width and addressing-mode changes for scaled index memory operands. The uppercase mnemonic is accepted here, so case-insensitive parsing is implicitly part of the test surface.

## Test/Build Signals
The descriptor assembles `SRC` at `-Ox` and the reference at `-O0 -DBIN`. Passing means the optimized source pass still emits bytes matching the literal reference. Parser rejection or byte mismatches indicate AVX-NE-CONVERT support problems.
