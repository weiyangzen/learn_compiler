# Research: sources/nasm/test/bcd.asm

## Purpose
Packed BCD constant emission coverage for the `dt` directive. The fixture assembles multiple decimal forms to a binary output so the parser, decimal conversion, and ten-byte data writer agree.

## Important APIs/Data Structures
The important assembler-facing surfaces are assembler mode: mode inferred by output format or fixture defaults; directives/pseudo-ops: `dt`; instructions/macros invoked: none visible.

## Control Flow
The fixture is mostly declarative: NASM parses mode/output directives, validates operands or data constants, resolves any expressions, and emits or rejects the line according to the selected backend. Control flow inside the assembled program is minimal; the regression signal comes from encoding, data layout, or diagnostics.

## Dependencies
Dependencies are NASM lexer/parser; expression evaluator; selected output backend; embedded tests: `optimized` with `-Ox -fbin -obcd.bin` -> `stdout stderr bcd.bin`; source comments identify context: Testname=optimized; Arguments=-Ox -fbin -obcd.bin; Files=stdout stderr bcd.bin.

## Integration Points
Integration points are the NASM test harness reads the `Testname`, `Arguments`, and `Files` comment metadata to assemble expected outputs; backend coverage includes `bin`, `bcd.bin`.

## Risks
Risks include data constant parsing and endian/size handling must remain exact.

## Test/Build Signals
line count: 23; byte count: 414; test/build metadata: `optimized` with `-Ox -fbin -obcd.bin` -> `stdout stderr bcd.bin`; successful signal is matching stdout/stderr and listed output files under the declared optimization/output-format variants.
