# Research: sources/nasm/test/expimp.asm

## Purpose
Binary backend expression optimization regression with import/export-like forward references, jumps, `imul`, and conditional error modes. It compares `-O0`, `-O1`, and `-Ox` behavior.

## Important APIs/Data Structures
The important assembler-facing surfaces are assembler mode: 32-bit; directives/pseudo-ops: `bits`, `%ifdef`, `%endif`, `times`; instructions/macros invoked: `jmp`, `add`, `imul`; labels/symbols: `start`, `forward`, `faraway`.

## Control Flow
Assembly begins in the preprocessor: macro definitions, conditional blocks, assignments, and repetition directives expand into the final token stream. NASM then parses emitted data directives or instruction lines, resolves labels/expressions, and writes the requested object or binary output. The key control-flow behavior is whether preprocessing stops at the intended `%endif`, `%endrep`, `%endmacro`, or `%exitrep` boundary and whether generated labels remain in scope.

## Dependencies
Dependencies are NASM lexer/parser; preprocessor; x86 instruction tables; expression evaluator; selected output backend; embedded tests: `O0` with `-O0 -fbin -oexpimp.bin` -> `stdout stderr expimp.bin`; `O1` with `-O1 -fbin -oexpimp.bin` -> `stdout stderr expimp.bin`; `Ox` with `-Ox -fbin -oexpimp.bin` -> `stdout stderr expimp.bin`; `error-O0` with `-O0 -fbin -oexpimp.bin -DERROR` -> `stdout stderr expimp.bin`; `error-Ox` with `-Ox -fbin -oexpimp.bin -DERROR` -> `stdout stderr expimp.bin`; source comments identify context: Testname=O0; Arguments=-O0 -fbin -oexpimp.bin; Files=stdout stderr expimp.bin, Testname=O1; Arguments=-O1 -fbin -oexpimp.bin; Files=stdout stderr expimp.bin, Testname=Ox; Arguments=-Ox -fbin -oexpimp.bin; Files=stdout stderr expimp.bin.

## Integration Points
Integration points are the NASM test harness reads the `Testname`, `Arguments`, and `Files` comment metadata to assemble expected outputs; backend coverage includes `bin`, `expimp.bin`.

## Risks
Risks include macro/context changes may alter generated tokens, line numbers, or termination behavior; instruction-table refactors can accidentally change accepted operands, prefixes, or encodings; backend layout and relocation changes can affect binary/object bytes.

## Test/Build Signals
line count: 90; byte count: 2787; test/build metadata: `O0` with `-O0 -fbin -oexpimp.bin` -> `stdout stderr expimp.bin`; `O1` with `-O1 -fbin -oexpimp.bin` -> `stdout stderr expimp.bin`; `Ox` with `-Ox -fbin -oexpimp.bin` -> `stdout stderr expimp.bin`; `error-O0` with `-O0 -fbin -oexpimp.bin -DERROR` -> `stdout stderr expimp.bin`; `error-Ox` with `-Ox -fbin -oexpimp.bin -DERROR` -> `stdout stderr expimp.bin`; successful signal is matching stdout/stderr and listed output files under the declared optimization/output-format variants.
