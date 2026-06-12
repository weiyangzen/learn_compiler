# Research: sources/nasm/test/sha-64.asm

## Purpose
64-bit SHA/SHA512 instruction encoding coverage for SHA1, SHA256, and vector SHA512 mnemonics with register and memory operands.

## Important APIs/Data Structures
Uses BITS 64, XMM/YMM registers, immediates for sha1rnds4, and memory operands based on rax/rbx.

## Control Flow
Straight-line instruction list checks instruction table matching and ModRM/SIB/immediate encoding.

## Dependencies
Depends on NASM built-in parser, preprocessor, instruction tables, and output backends named by test metadata; no runtime library dependency is present.

## Integration Points
Integrated through NASM test metadata comments or paired Travis JSON descriptors that invoke nasm and compare stdout, stderr, or produced binary/object files.

## Risks
Feature-table updates can change accepted forms; memory operand size inference must remain correct.

## Test/Build Signals
Test metadata assembles to ELF object and compares stdout/stderr and object output.
