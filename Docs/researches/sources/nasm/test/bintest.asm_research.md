# Research: sources/nasm/test/bintest.asm

## Purpose
Flat binary format smoke test that emits code, data, and BSS-like symbols into a `.COM`-style image. It checks `org`, `bits 16`, section ordering, pointer constants, and simple 8086 control flow.

## Important APIs/Data Structures
The important assembler-facing surfaces are assembler mode: 16-bit; directives/pseudo-ops: `bits`, `org`, `section`; instructions/macros invoked: `mov`, `jmp`, `int`, `endx`, `start`, `.loop`, `push`, `pop`, `loop`, `datasym`; sections/segments: `.text`, `.data`, `.bss`.

## Control Flow
The source emits straightforward assembly control flow: labels mark entry or local targets, branch/call/return instructions connect those blocks, and data or external symbols provide operands. NASM's relevant path is parse, symbol resolution, relocation selection, and backend emission rather than execution inside the test harness.

## Dependencies
Dependencies are NASM lexer/parser; x86 instruction tables; expression evaluator; selected output backend; embedded tests: `unoptimized` with `-O0 -fbin -obintest.bin` -> `stdout stderr bintest.bin`; `optimized` with `-Ox -fbin -obintest.bin` -> `stdout stderr bintest.bin`; source comments identify context: Testname=unoptimized; Arguments=-O0 -fbin -obintest.bin; Files=stdout stderr bin, Testname=optimized;   Arguments=-Ox -fbin -obintest.bin; Files=stdout stderr bin, test source file for assembling to binary files.

## Integration Points
Integration points are the NASM test harness reads the `Testname`, `Arguments`, and `Files` comment metadata to assemble expected outputs; backend coverage includes `bin`, `bintest.bin`.

## Risks
Risks include instruction-table refactors can accidentally change accepted operands, prefixes, or encodings; backend layout and relocation changes can affect binary/object bytes.

## Test/Build Signals
line count: 59; byte count: 1559; test/build metadata: `unoptimized` with `-O0 -fbin -obintest.bin` -> `stdout stderr bintest.bin`; `optimized` with `-Ox -fbin -obintest.bin` -> `stdout stderr bintest.bin`; successful signal is matching stdout/stderr and listed output files under the declared optimization/output-format variants.
