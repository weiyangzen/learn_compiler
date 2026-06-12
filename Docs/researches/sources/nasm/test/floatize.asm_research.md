# Research: sources/nasm/test/floatize.asm

## Purpose
Float conversion macro/regression fixture using `%assign` and integer data directives. It validates compile-time conversion into word/dword/qword data values.

## Important APIs/Data Structures
The important assembler-facing surfaces are assembler mode: mode inferred by output format or fixture defaults; directives/pseudo-ops: `%assign`, `dw`, `dd`, `dq`; instructions/macros invoked: none visible.

## Control Flow
Assembly begins in the preprocessor: macro definitions, conditional blocks, assignments, and repetition directives expand into the final token stream. NASM then parses emitted data directives or instruction lines, resolves labels/expressions, and writes the requested object or binary output. The key control-flow behavior is whether preprocessing stops at the intended `%endif`, `%endrep`, `%endmacro`, or `%exitrep` boundary and whether generated labels remain in scope.

## Dependencies
Dependencies are NASM lexer/parser; preprocessor; expression evaluator; selected output backend; embedded tests: `unoptimized` with `-O0 -fbin -ofloatize.bin` -> `stdout stderr floatize.bin`; `optimized` with `-Ox -fbin -ofloatize.bin` -> `stdout stderr floatize.bin`; source comments identify context: Testname=unoptimized; Arguments=-O0 -fbin -ofloatize.bin; Files=stdout stderr fl, Testname=optimized;   Arguments=-Ox -fbin -ofloatize.bin; Files=stdout stderr fl.

## Integration Points
Integration points are the NASM test harness reads the `Testname`, `Arguments`, and `Files` comment metadata to assemble expected outputs; backend coverage includes `bin`, `floatize.bin`.

## Risks
Risks include macro/context changes may alter generated tokens, line numbers, or termination behavior; data constant parsing and endian/size handling must remain exact.

## Test/Build Signals
line count: 19; byte count: 510; test/build metadata: `unoptimized` with `-O0 -fbin -ofloatize.bin` -> `stdout stderr floatize.bin`; `optimized` with `-Ox -fbin -ofloatize.bin` -> `stdout stderr floatize.bin`; successful signal is matching stdout/stderr and listed output files under the declared optimization/output-format variants.
