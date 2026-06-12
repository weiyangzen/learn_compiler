# Research: sources/nasm/test/float8.asm

## Purpose
8-bit floating-point constant regression for zeros, denormals, normals, infinities, and NaNs. It verifies NASM float8 literal handling through byte data output.

## Important APIs/Data Structures
The important assembler-facing surfaces are assembler mode: mode inferred by output format or fixture defaults; directives/pseudo-ops: `db`; instructions/macros invoked: none visible.

## Control Flow
The fixture is mostly declarative: NASM parses mode/output directives, validates operands or data constants, resolves any expressions, and emits or rejects the line according to the selected backend. Control flow inside the assembled program is minimal; the regression signal comes from encoding, data layout, or diagnostics.

## Dependencies
Dependencies are NASM lexer/parser; expression evaluator; selected output backend; embedded tests: `unoptimized` with `-O0 -fbin -ofloat8.bin` -> `stdout stderr float8.bin`; `optimized` with `-Ox -fbin -ofloat8.bin` -> `stdout stderr float8.bin`; source comments identify context: Testname=unoptimized; Arguments=-O0 -fbin -ofloat8.bin; Files=stdout stderr floa, Testname=optimized;   Arguments=-Ox -fbin -ofloat8.bin; Files=stdout stderr floa, Test of 8-bit floating-point constants.

## Integration Points
Integration points are the NASM test harness reads the `Testname`, `Arguments`, and `Files` comment metadata to assemble expected outputs; backend coverage includes `bin`, `float8.bin`.

## Risks
Risks include data constant parsing and endian/size handling must remain exact.

## Test/Build Signals
line count: 135; byte count: 2522; test/build metadata: `unoptimized` with `-O0 -fbin -ofloat8.bin` -> `stdout stderr float8.bin`; `optimized` with `-Ox -fbin -ofloat8.bin` -> `stdout stderr float8.bin`; successful signal is matching stdout/stderr and listed output files under the declared optimization/output-format variants.
