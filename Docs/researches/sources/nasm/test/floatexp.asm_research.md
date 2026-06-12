# Research: sources/nasm/test/floatexp.asm

## Purpose
Floating-point expression regression in instruction immediates and data contexts. It checks NASM expression parsing for float literals across many exponent and radix forms.

## Important APIs/Data Structures
The important assembler-facing surfaces are assembler mode: 64-bit; directives/pseudo-ops: `bits`; instructions/macros invoked: `mov`.

## Control Flow
The fixture is mostly declarative: NASM parses mode/output directives, validates operands or data constants, resolves any expressions, and emits or rejects the line according to the selected backend. Control flow inside the assembled program is minimal; the regression signal comes from encoding, data layout, or diagnostics.

## Dependencies
Dependencies are NASM lexer/parser; x86 instruction tables; expression evaluator; selected output backend; embedded tests: `unoptimized` with `-O0 -fbin -ofloatexp.bin` -> `stdout stderr floatexp.bin`; `optimized` with `-Ox -fbin -ofloatexp.bin` -> `stdout stderr floatexp.bin`; source comments identify context: Testname=unoptimized; Arguments=-O0 -fbin -ofloatexp.bin; Files=stdout stderr fl, Testname=optimized;   Arguments=-Ox -fbin -ofloatexp.bin; Files=stdout stderr fl, Test of floating-point formats.

## Integration Points
Integration points are the NASM test harness reads the `Testname`, `Arguments`, and `Files` comment metadata to assemble expected outputs; backend coverage includes `bin`, `floatexp.bin`.

## Risks
Risks include instruction-table refactors can accidentally change accepted operands, prefixes, or encodings.

## Test/Build Signals
line count: 382; byte count: 13129; test/build metadata: `unoptimized` with `-O0 -fbin -ofloatexp.bin` -> `stdout stderr floatexp.bin`; `optimized` with `-Ox -fbin -ofloatexp.bin` -> `stdout stderr floatexp.bin`; successful signal is matching stdout/stderr and listed output files under the declared optimization/output-format variants.
