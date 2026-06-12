# Research: sources/valgrind/none/tests/x86/insn_fpu.def

## Purpose

`insn_fpu.def` is a declarative x87/FPU instruction fixture. It captures expected behavior for floating arithmetic, comparison, stack movement, integer-FPU conversion, control-word-sensitive rounding, status-word updates, and some SSE3-era x87 truncating store instructions.

## Important APIs/Data Structures

The file uses records with typed x87 operands such as `st0.ps`, `st2.pd`, `m32.ps`, `m64.pd`, `m16.sw`, `m32.sd`, `m64.sq`, `fpucw[mask,value]`, `fpusw[mask,value]`, and `eflags[mask,value]`. It covers instructions including `fnop`, `fabs`, `fadd*`, `fcom*`, `fcomi*`, `fucomi*`, `fchs`, `fdiv*`, `fmul*`, `frndint`, `fsub*`, `fxch`, and `fisttp*`.

## Control Flow

The file has no direct control flow. A generator is expected to load the x87 stack and memory operands, set the FPU control word where requested, execute one instruction, then capture the stack, memory, `fpusw`, or `eflags` fields selected by the expected result.

## Dependencies

It depends on the instruction-test generator's x87 operand grammar, host assembler support for x87 mnemonics, and floating-point formatting rules that make expected textual outputs reproducible. Hardware and Valgrind must agree on x87 precision, stack-pop behavior, and rounding control.

## Integration Points

The fixture integrates with Valgrind/VEX x87 decoding, FPU stack tracking, lazy flag/status modeling, and the test output comparator. It is a regression surface for old IA-32 programs that still use x87 instead of SSE scalar floating point.

## Risks

Risks include host-dependent floating formatting, precision differences between x87 extended precision and expected decimal strings, and subtle stack-pop semantics for `*p` instructions. Undefined status bits and exceptional cases are not the focus, so extending the file without careful masks could create flaky tests.

## Test/Build Signals

Strong signals are successful assembly of generated x87 tests, expected values for arithmetic and stack-pop instructions, correct `fpucw`-driven `frndint` results, and matching `fpusw`/`eflags` masks for compare instructions.
