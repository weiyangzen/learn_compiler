# Research: sources/nasm/test/far64.asm

## Purpose
64-bit far branch/call regression for BR2039212. It validates diagnostic and encoding behavior for far `jmp`/`call`-style operands in binary mode.

## Important APIs/Data Structures
The important assembler-facing surfaces are assembler mode: 64-bit; directives/pseudo-ops: `bits`; instructions/macros invoked: `call`, `jmp`.

## Control Flow
The source emits straightforward assembly control flow: labels mark entry or local targets, branch/call/return instructions connect those blocks, and data or external symbols provide operands. NASM's relevant path is parse, symbol resolution, relocation selection, and backend emission rather than execution inside the test harness.

## Dependencies
Dependencies are NASM lexer/parser; x86 instruction tables; expression evaluator; selected output backend; embedded tests: `test` with `-fbin -ofar64.bin` -> `stdout stderr far64.bin`; source comments identify context: Testname=test; Arguments=-fbin -ofar64.bin; Files=stdout stderr far64.bin, BR 2039212.

## Integration Points
Integration points are the NASM test harness reads the `Testname`, `Arguments`, and `Files` comment metadata to assemble expected outputs; backend coverage includes `bin`, `far64.bin`.

## Risks
Risks include instruction-table refactors can accidentally change accepted operands, prefixes, or encodings.

## Test/Build Signals
line count: 10; byte count: 215; test/build metadata: `test` with `-fbin -ofar64.bin` -> `stdout stderr far64.bin`; successful signal is matching stdout/stderr and listed output files under the declared optimization/output-format variants.
