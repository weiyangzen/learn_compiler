# Research: sources/nasm/test/crc32.asm

## Purpose
SSE4.2 `crc32` encoding regression with conditional preprocessor branches. It validates operand-size variants and mode-specific instruction forms.

## Important APIs/Data Structures
The important assembler-facing surfaces are assembler mode: mode inferred by output format or fixture defaults; directives/pseudo-ops: `%if`, `%elif`, `%else`, `%endif`; instructions/macros invoked: `crc32`.

## Control Flow
Assembly begins in the preprocessor: macro definitions, conditional blocks, assignments, and repetition directives expand into the final token stream. NASM then parses emitted data directives or instruction lines, resolves labels/expressions, and writes the requested object or binary output. The key control-flow behavior is whether preprocessing stops at the intended `%endif`, `%endrep`, `%endmacro`, or `%exitrep` boundary and whether generated labels remain in scope.

## Dependencies
Dependencies are NASM lexer/parser; preprocessor; x86 instruction tables; expression evaluator; selected output backend; embedded tests: `test` with `-fbin -ocrc32.bin` -> `stdout stderr crc32.bin`; source comments identify context: Testname=test; Arguments=-fbin -ocrc32.bin; Files=stdout stderr crc32.bin.

## Integration Points
Integration points are the NASM test harness reads the `Testname`, `Arguments`, and `Files` comment metadata to assemble expected outputs; backend coverage includes `bin`, `crc32.bin`.

## Risks
Risks include macro/context changes may alter generated tokens, line numbers, or termination behavior; instruction-table refactors can accidentally change accepted operands, prefixes, or encodings.

## Test/Build Signals
line count: 35; byte count: 582; test/build metadata: `test` with `-fbin -ocrc32.bin` -> `stdout stderr crc32.bin`; successful signal is matching stdout/stderr and listed output files under the declared optimization/output-format variants.
