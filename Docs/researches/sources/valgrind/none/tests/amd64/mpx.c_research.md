# Research: sources/valgrind/none/tests/amd64/mpx.c

## Purpose

This test checks that Intel MPX instructions and `bnd`-prefixed control transfers are accepted and treated as no-ops in the tested Valgrind configuration where MPX is disabled.

## Important APIs/Data Structures

The program consists of `main` and a sequence of inline assembly statements. It uses MPX bound registers `%bnd0` through `%bnd3`, bound move/create/check instructions (`bndmov`, `bndmk`, `bndcl`, `bndcu`, `bndcn`), bound pointer load/store (`bndldx`, `bndstx`), and `bnd`-prefixed `call`, `jmp`, and `ret`.

There are no C data structures beyond `argc`/`argv`; the stack and general registers referenced in assembly are used only to form instruction encodings.

## Control Flow

`main` first emits `bndmov` stores to save bound registers, then emits representative MPX bound creation/check and pointer instructions. It executes a small inline `bnd call foo`, `bnd jmp end`, `foo: bnd ret`, `end: nop` control-flow sequence, restores the bound registers, and returns zero.

## Dependencies

The file depends on assembler support for MPX syntax and an amd64 target. Runtime correctness in this test depends on Valgrind treating these instructions as disabled no-ops rather than enforcing bounds.

## Integration Points

This executable integrates with the amd64 `none` tests as a decoder/regression check for MPX opcodes. It is specifically aimed at ensuring dynamic linker style bound-register save/restore sequences and `bnd` control-flow prefixes do not crash or mis-translate.

## Risks

The inline assembly uses registers such as `%rax`, `%rdx`, `%rdi`, `%rbx`, and `%r12` without C-level constraints because the intended behavior is no-op decoding, not meaningful MPX execution. If MPX becomes enabled or modeled strictly, these random operands could fault or become invalid. Toolchains without MPX assembler support will fail to build the test.

## Test/Build Signals

The expected signal is successful build and clean exit with status zero, usually without substantive stdout. Build failures indicate assembler support gaps; runtime faults indicate MPX instructions were not treated as harmless disabled operations in this test context.
