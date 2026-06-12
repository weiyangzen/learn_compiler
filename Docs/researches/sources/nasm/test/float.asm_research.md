# Research: sources/nasm/test/float.asm

## Purpose
Floating-point constant format regression across byte, word, dword, qword, ten-byte, OWORD, and bfloat-like data directives. It validates parsing and binary emission of representative constants.

## Important APIs/Data Structures
The important assembler-facing surfaces are assembler mode: mode inferred by output format or fixture defaults; directives/pseudo-ops: `%use`, `db`, `dw`, `dd`, `dq`, `dt`, `do`; instructions/macros invoked: `bf16`.

## Control Flow
Assembly begins in the preprocessor: macro definitions, conditional blocks, assignments, and repetition directives expand into the final token stream. NASM then parses emitted data directives or instruction lines, resolves labels/expressions, and writes the requested object or binary output. The key control-flow behavior is whether preprocessing stops at the intended `%endif`, `%endrep`, `%endmacro`, or `%exitrep` boundary and whether generated labels remain in scope.

## Dependencies
Dependencies are NASM lexer/parser; preprocessor; x86 instruction tables; expression evaluator; selected output backend; embedded tests: `unoptimized` with `-O0 -fbin -ofloat.bin` -> `stdout stderr float.bin`; `optimized` with `-Ox -fbin -ofloat.bin` -> `stdout stderr float.bin`; source comments identify context: Testname=unoptimized; Arguments=-O0 -fbin -ofloat.bin; Files=stdout stderr float, Testname=optimized;   Arguments=-Ox -fbin -ofloat.bin; Files=stdout stderr float, Test of floating-point formats.

## Integration Points
Integration points are the NASM test harness reads the `Testname`, `Arguments`, and `Files` comment metadata to assemble expected outputs; backend coverage includes `bin`, `float.bin`.

## Risks
Risks include macro/context changes may alter generated tokens, line numbers, or termination behavior; instruction-table refactors can accidentally change accepted operands, prefixes, or encodings; data constant parsing and endian/size handling must remain exact.

## Test/Build Signals
line count: 220; byte count: 3893; test/build metadata: `unoptimized` with `-O0 -fbin -ofloat.bin` -> `stdout stderr float.bin`; `optimized` with `-Ox -fbin -ofloat.bin` -> `stdout stderr float.bin`; successful signal is matching stdout/stderr and listed output files under the declared optimization/output-format variants.
