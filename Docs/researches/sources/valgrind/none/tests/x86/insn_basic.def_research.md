# Research: sources/valgrind/none/tests/x86/insn_basic.def

## Purpose

`insn_basic.def` is a table-style x86 instruction fixture for Valgrind's `none/tests/x86` instruction tests. It enumerates baseline IA-32 integer, flag, bit, rotate, shift, exchange, and legacy ASCII-adjust instructions with concrete operands and expected results so a generator can build deterministic instruction-behavior tests.

## Important APIs/Data Structures

The file is not C code; each substantive line is a declarative test record. Records use the shape `mnemonic operands => outputs`, with typed operand/result atoms such as `r8.ub`, `m16.uw`, `r32.ud`, `eax.ud`, `eflags[mask,value]`, and result positions like `0`, `1`, and `2`. Lines prefixed with `###` appear to mark disabled, special, or generator-sensitive cases while preserving expected semantics in the data set.

## Control Flow

There is no runtime control flow in the file. The intended flow is external: a test generator reads each record, initializes the requested registers, memory, and flags, emits the named instruction form, captures the changed outputs and selected flags, and compares them with the right-hand side.

## Dependencies

The file depends on the grammar understood by the Valgrind x86 instruction-test generator and on IA-32 assembler support for the listed mnemonics. It covers operand conventions for registers, memory operands, immediates, and `eflags`; the parser and harness must supply the actual executable wrapper.

## Integration Points

This fixture integrates with generated x86 instruction tests, expected-output files, and Valgrind/VEX x86 decoder and IR semantics. It is especially relevant to carry/overflow/parity/sign/zero flag handling, byte/word/dword operand sizing, and memory-vs-register ModRM encodings.

## Risks

The main risks are fixture drift from real x86 semantics, parser ambiguity in typed atoms, and false failures caused by instructions whose undefined flags are compared too strictly. Disabled `###` records are also a maintenance risk because they may represent known unsupported forms or historically fragile cases.

## Test/Build Signals

Good signals are successful generation of the x86 instruction test program, assembly of all enabled records on a 32-bit-capable toolchain, and stable output comparisons for arithmetic, bit-test, rotate/shift, `sahf`, `xadd`, `xchg`, and logical instruction cases under Valgrind.
