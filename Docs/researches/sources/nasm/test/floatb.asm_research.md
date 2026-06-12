# Research: sources/nasm/test/floatb.asm

## Purpose
Problem-number floating-point regression with known overflow, rounding, and encoding cases. It anchors expected byte/word/dword/qword/tbyte encodings for edge literals.

## Important APIs/Data Structures
The important assembler-facing surfaces are assembler mode: 64-bit; directives/pseudo-ops: `bits`, `dd`, `dq`, `dt`, `dw`, `do`, `db`; instructions/macros invoked: none visible.

## Control Flow
The fixture is mostly declarative: NASM parses mode/output directives, validates operands or data constants, resolves any expressions, and emits or rejects the line according to the selected backend. Control flow inside the assembled program is minimal; the regression signal comes from encoding, data layout, or diagnostics.

## Dependencies
Dependencies are NASM lexer/parser; expression evaluator; selected output backend; embedded tests: `unoptimized` with `-O0 -fbin -ofloatb.bin` -> `stdout stderr floatb.bin`; `optimized` with `-Ox -fbin -ofloatb.bin` -> `stdout stderr floatb.bin`; source comments identify context: Testname=unoptimized; Arguments=-O0 -fbin -ofloatb.bin; Files=stdout stderr floa, Testname=optimized;   Arguments=-Ox -fbin -ofloatb.bin; Files=stdout stderr floa, Known problematic floating-point numbers and their proper.

## Integration Points
Integration points are the NASM test harness reads the `Testname`, `Arguments`, and `Files` comment metadata to assemble expected outputs; backend coverage includes `bin`, `floatb.bin`.

## Risks
Risks include data constant parsing and endian/size handling must remain exact.

## Test/Build Signals
line count: 60; byte count: 1231; test/build metadata: `unoptimized` with `-O0 -fbin -ofloatb.bin` -> `stdout stderr floatb.bin`; `optimized` with `-Ox -fbin -ofloatb.bin` -> `stdout stderr floatb.bin`; successful signal is matching stdout/stderr and listed output files under the declared optimization/output-format variants.
